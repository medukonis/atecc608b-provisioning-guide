# Provisioning an ATECC608B for a One-Way IoT Collar
## A field guide, with the mistakes included

Version 1.0 — 2026-12-12

This guide describes how to provision a Microchip ATECC608B secure element
for a battery-powered IoT collar that sends encrypted, signed telemetry
one-way to a backend (collar → access point → server). It is the process we
settled after burning several chips learning what the datasheet does not
make obvious. Every gotcha in here cost us a chip or a day. The final
process provisioned a fresh chip cleanly and passed all 12 acceptance
checks on the first run.

It is written for the generic ATECC608B (e.g. ATECC608B-SSHDA-B, SOIC-8).
Trust&GO / TrustFLEX pre-provisioned variants cannot run this process —
their configuration is already locked to Microchip's templates.

---

## 1. What the chip holds, and why

| Slot | Contents | Why |
|---|---|---|
| 0 | ECDSA P-256 private key, generated on-chip | Signs telemetry. The private key never leaves the chip. The public key is recorded in the backend at provisioning. |
| 5 | AES-128 key (payload) | Encrypts the telemetry payload so a passive RF sniffer can't read location data. |
| 7 | AES-128 key (identity) | Encrypts identity fields. One key, one purpose — key separation. |
| 8 | PNM2 label (416 bytes) | A plain-text provisioning record: spec version, spec hash, date. Readable later to identify how the chip was provisioned. |
| 10 | Backend public key 1 (active) | Lets the collar verify backend messages / firmware later (two-way, OTA). Written now because the data zone locks forever. |
| 11 | Backend public key 2 (spare) | Rotation spare if key 1 is compromised. |
| 12 | Backend public key 3 (spare) | Second rotation spare. |
| OTP | SHA-256(serial ‖ slot 0 public key), 32 bytes | Binds the chip identity to its key. Remaining 32 OTP bytes left erased (0xFF). |

Decisions baked into this layout:

- **ChipOptions = 0x0000** (I/O protection off). The threat model is RF
  sniffing, not a lab attacker on the I2C bus. Slot 6 (the I/O protection
  key slot) stays empty.
- **Two AES keys**, not one, so payload and identity encryption are
  separated.
- **Backend keys are written at provisioning even though v1 is one-way.**
  Once the data zone is locked you can never add them. Empty slots now
  means no two-way communication or OTA verification, ever, on that chip.
- **Slot 0's public key is not stored in a slot.** It is derived at
  provisioning and recorded in the backend. The collar only needs the
  private half.

## 2. What you need

- A fresh, unlocked ATECC608B on an I2C bus (address 0x60, 100 kHz is fine).
  SOIC-8 wiring: pin 4 GND, pin 5 SDA, pin 6 SCL, pin 8 VCC (3.3 V);
  pins 1–3 and 7 are no-connects.
- Three backend ECDSA P-256 keypairs, generated offline. Private keys stay
  offline, passphrase-encrypted. Key 1 is active; keys 2 and 3 are spares.
- Two AES-128 keys, generated offline.
- A host program that speaks the ATECC command protocol (wake, command
  frames with CRC, sleep) — or CryptoAuthLib.
- Discipline: provisioning is **one-shot**. Locks are irreversible. A chip
  that fails post-lock verification is scrap. Read everything twice,
  write once, verify after every lock.

## 3. The flow

```mermaid
flowchart TD
    A[Fresh chip on bus<br/>locks 55/55, SlotLocked FFFF] --> B[Read identity<br/>serial + factory config]
    B --> C[Write config words]
    C --> D[Lock config zone]
    D --> E[GenKey slot 0<br/>private on-chip, derive public]
    E --> F[Write OTP fingerprint<br/>SHA-256 of serial + public key]
    F --> G[Write PNM2 label, slot 8<br/>13 x 32-byte blocks]
    G --> H[Write AES keys<br/>slots 5 and 7, 1 block each]
    H --> I[Write backend public keys<br/>slots 10, 11, 12<br/>3 blocks each, padded format]
    I --> J[Validate slots 11 and 12<br/>parent-signed authorization]
    J --> K{Validate<br/>accepted?}
    K -- No --> X[STOP before Data Lock<br/>one-shot consumed,<br/>chip not locked]
    K -- Yes --> L[Lock data zone<br/>unconditional]
    L --> M[Lock slots 0, 8, 10]
    M --> N[Run 12 acceptance checks]
    N --> O{All 12 pass?}
    O -- Yes --> P[Provisioned collar chip<br/>record slot 0 public key<br/>in backend]
    O -- No --> Q[Scrap chip<br/>do not enroll]
```

The ordering that matters: **Validate happens after the backend writes and
before the data-zone lock**, and a rejected Validate stops the run before
the lock. That way a bad authorization never locks a chip into a failed
state.

## 4. Step by step

### 4.1 Confirm the chip is fresh

Read the config zone. A fresh chip reports zone locks `55 55` and
SlotLocked `FFFF`. Record the 9-byte serial and hash the 128-byte factory
config — you will pin both in your execution record so the run can prove
it provisioned the intended chip. If the part is not what you expect, or
the state is wrong, stop. Wrong part/state stops that unit, always.

### 4.2 Write the config, then lock it

Write the SlotConfig / KeyConfig words for the layout in §1, read the
config back, and compare against your target before locking. Then issue
the config-zone Lock. After this, slot policies are permanent — this is
the first point of no return, so the readback comparison is not optional.

### 4.3 Generate the device key

GenKey on slot 0 with Param1 `0x04` generates the private key on-chip;
Param1 `0x00` derives the public key. Record the public key — it is the
backend enrollment record. It is not secret.

### 4.4 OTP fingerprint and label

Write `SHA-256(serial ‖ slot0_public_key)` (32 bytes) to OTP bytes 0–31.
Leave bytes 32–63 erased. Write the PNM2 label to slot 8 as thirteen
32-byte blocks: magic `PNM2`, spec version, spec hash, date, zero padding.

### 4.5 AES keys

Each AES slot image is 36 bytes: the 16-byte key followed by 20 bytes of
`0xFF`. **Write only the first 32-byte block.** The trailing 4 bytes are
already `0xFF` (erased state) and must not be written — see Gotcha 1.

### 4.6 Backend public keys — padded format, three blocks

Public keys must be stored in Microchip's **Stored Public Key Format**:
each coordinate padded to 36 bytes.

```
image = 0x00000000 || X (32 bytes) || 0x00000000 || Y (32 bytes)   = 72 bytes
```

Note that bytes 64–71 are the **last 8 bytes of the Y coordinate**, not
padding. Write the image as three 32-byte blocks; block 2 is
`image[64:72]` followed by 24 zero bytes. This is exactly what
CryptoAuthLib's `calib_write_pubkey` does. A contiguous X‖Y layout will
write fine and then fail Stored Verify forever — see Gotcha 2.

Slot 10 is the **parent** key. Slots 11 and 12 are its children. Slot 10
keeps `PubInfo = 0` and is verified by full-image readback; it is not
itself Validated.

### 4.7 Validate slots 11 and 12

A freshly written backend key sits in the **invalidated** state, and
Stored Verify refuses it (status `0x0F`). Each child slot must be
**Validated** — set to the validated state by an authorization signed with
the parent (key 1) private key. This is the step everyone misses; see
Gotcha 4.

For each child slot, the authorization file is 115 bytes:

```
challenge (32 bytes, fresh random) || signature (64 bytes r||s) || OtherData (19 bytes)
```

The signature is ECDSA P-256 over a digest derived from the chip serial,
the child key image, and the challenge (§5). The parent private key never
touches the provisioning host's automation — a human signs the digest
offline and hands back only the signature.

On the chip, each Validate is one wake session:
Nonce (mode `0x03`, the challenge into TempKey) → GenKey digest
(mode `0x10`) → Verify in Validate mode (`0x03`) with the authorization.
Success returns status `0x00`. **If either Validate is rejected, stop —
do not proceed to the data-zone lock.**

### 4.8 Lock the data zone, then the slots

Issue the data-zone Lock **unconditionally** (Param1 `0x81`). Do not use
the checked lock — see Gotcha 5. Read back the label and slot 10 image to
confirm. Then lock slots 0, 8, and 10 individually
(Param1 = `0x02 | (slot << 2)`). Final state: zone locks `00 00`,
SlotLocked `0xFAFE`.

### 4.9 Verify — the 12 acceptance checks

Run all twelve against the locked chip. Any failure = scrap, no
enrollment, no exceptions.

1. Bus isolation — only 0x60 answers.
2. Serial matches the staged chip.
3. Configuration hash matches the provisioned target.
4. Zone locks `0000`.
5. Slot locks `fafe`.
6. Device public key matches the provisioned key.
7. PNM2 label hash matches.
8. Device signing — fresh challenge, signature verifies.
9. Backend slot 10 image hash matches (full 72 bytes).
10. OTP fingerprint matches; reserved bytes still `0xFF`.
11. AES slots 5 and 7 — encrypt the zero block, compare to known answer.
12. Backend Stored Verify — slots 11 and 12 both return `0x00`.

## 5. The Validate authorization, in code

The digest the parent key signs mirrors CryptoAuthLib's
`atcah_gen_key_msg` + `atcah_sign_internal_msg` for the Validate sequence:

```python
from hashlib import sha256

def stored_coordinates(image: bytes) -> bytes:
    """72-byte padded image -> 64-byte X||Y."""
    return image[4:36] + image[40:72]

def validation_digest(serial_hex: str, slot: int, image: bytes, nonce: bytes):
    """Return (digest_to_sign, other_data) for a child-slot Validate.

    serial_hex: 9-byte chip serial, hex. slot: 11 or 12.
    image: the 72-byte padded child public-key image.
    nonce: fresh 32-byte challenge (also the authorization's first field).
    """
    sn = bytes.fromhex(serial_hex)
    assert len(sn) == 9 and slot in (11, 12) and len(nonce) == 32 and len(image) == 72
    # Fixed Nonce loads TempKey; GenKey digest mode substitutes its three
    # OtherData bytes for mode/KeyID in the 128-byte message.
    temp = sha256(nonce + b"\x40" + bytes(3) + sn[8:] + sn[:2]
                  + bytes(25) + stored_coordinates(image)).digest()
    # OtherData: TempKey flags encode GenKeyData, fixed source, and slot.
    other = bytes(7) + bytes((0x50 | slot,)) + bytes(8) + b"\x01\x00\x00"
    message = temp + b"\x41" + other[:10] + sn[8:] + other[10:14] + sn[:2] + other[14:]
    return sha256(message).digest(), other
```

Sign the digest with the parent private key **as a prehash** — do not hash
it again; the chip checks the signature against this exact digest:

```python
import getpass
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives.asymmetric.utils import (
    Prehashed, decode_dss_signature)

key = serialization.load_pem_private_key(
    open("backend1-private.encrypted.pem", "rb").read(),
    password=getpass.getpass("Key 1 passphrase: ").encode())
digest = bytes.fromhex("...digest from validation_digest()...")
der = key.sign(digest, ec.ECDSA(Prehashed(hashes.SHA256())))
r, s = decode_dss_signature(der)
signature = r.to_bytes(32, "big") + s.to_bytes(32, "big")   # 64-byte r||s
authorization = nonce + signature + other                     # 115 bytes
```

Before submitting, verify the signature against the parent **public** key
and recompute the digest from the staged files. A label swap between
slots 11 and 12, or a stale challenge, is caught here for free instead of
by the chip at the cost of the one-shot.

## 6. Gotchas — the expensive lessons

**1. The chip refuses 4-byte Data-zone writes.**
A Write in mode `0x02` (4-byte Data write) returns status `0x0F` with a
valid CRC, even when the frame and address are provably correct (the same
address accepts a 32-byte write). This is systematic, not a bad chip.
Design every slot image so it can be written in 32-byte blocks only, and
leave erased `0xFF` tails unwritten. Our AES image is 36 bytes; we write
one 32-byte block and skip the 4-byte tail entirely.

**2. Backend keys need the padded Stored format.**
Contiguous X‖Y (64 bytes) writes without complaint and then fails Stored
Verify, because the chip reads the coordinates from the padded offsets.
Use `0x00000000 ‖ X ‖ 0x00000000 ‖ Y` (72 bytes, three 32-byte blocks).
And bytes 64–71 are the tail of Y, not padding — truncating or zeroing
them corrupts the key.

**3. The AES opcode is `0x51`, and AES needs the data zone locked.**
Opcode `0x11` is not AES on this part; it returns `0x03`. With the correct
`0x51`, AES Encrypt still returns `0x03` while the data zone is unlocked,
and returns ciphertext once locked. Two separate traps with the same
symptom. Verify AES keys by known-answer (encrypt the zero block, compare
against host-side AES-ECB of the key's first 16 bytes) — secret slots
have no read path, by design.

**4. Stored Verify requires the validated state.**
Writing a backend key leaves it invalidated (first byte `0x00`). Stored
Verify (mode `0x20`) against an invalidated slot returns `0x0F` even when
the key bytes are perfect and the zone is locked. You must run Validate
(mode `0x03`) with a parent-signed authorization first (§4.7, §5). One
Validate per child slot; the parent slot itself is not Validated.

**5. Checked Data Lock does not work as documented.**
The checked lock (Param1 `0x01`, with the host-computed summary CRC) was
rejected with `0x0F` on every chip and every summary variant we tried,
including a byte-exact CryptoAuthLib reproduction. The host computation
was provably correct; the part's CRC input rules appear to differ from
the public model. Use the **unconditional** data-zone lock (Param1
`0x81`) and rely on readback + the 12 checks for assurance instead.

**6. You cannot read back what you wrote — until you lock.**
Data and OTP zones are unreadable while unlocked, and slots configured
secret with no encrypt-read have no read path at all, ever. Plan
verification accordingly: public material by readback after lock, secrets
by known-answer operations, keys by signing/verify operations.

**7. Never derive a Lock frame from memory.**
Lock Param1 values are easy to misremember and the failure is silent
until it isn't. Take every frame from CryptoAuthLib or a captured,
verified transcript:
config lock Param1 `0x00`; unconditional data lock `0x81`
(frame `07 17 81 0000 3a07`); slot lock Param1 `0x02 | (slot << 2)`.

**8. Separation by instruction is not access control.**
If a helper process must not see a file (a key, a report, a challenge),
keep it out of the shared directory — telling an agent or a script not to
read it is not a boundary. Same user, same filesystem, same access.

## 7. Command reference

Frames are `count || opcode || Param1 || Param2 (LE) || data || CRC (LE)`.
The CRC is the ATECC variant: register starts at 0; for each byte, for
each bit LSB-first, feedback = top bit of register XOR the data bit;
shift left; if feedback, XOR with `0x8005`. Output little-endian.
Known vectors: `crc(07 30 0000 00) = 0x5D03`, `crc(07 02 80 0000) = 0xAD09`.

```python
def atecc_crc(data: bytes) -> int:
    reg = 0
    for byte in data:
        for bit in range(8):
            feedback = (reg >> 15) ^ ((byte >> bit) & 1)
            reg = (reg << 1) & 0xFFFF
            if feedback:
                reg ^= 0x8005
    return reg
```

| Operation | Opcode | Param1 | Notes |
|---|---|---|---|
| Info | `0x30` | `0x00` | DevRev check (`00 00 60 03` = 608B). |
| Read | `0x02` | zone/mode | Config readable anytime; Data/OTP only after lock. |
| Write | `0x12` | `0x00` config, `0x81` OTP, `0x82` Data 32 B | **Never `0x02`** (4-byte Data) — Gotcha 1. |
| Lock | `0x17` | `0x00` config, `0x81` data unconditional, `0x02\|(slot<<2)` slot | Gotchas 5 and 7. |
| GenKey | `0x40` | `0x04` generate private, `0x00` derive public, `0x10` digest | Digest mode is part of Validate. |
| Nonce | `0x16` | `0x03` TempKey load, `0x43` message | Sign and Validate both start here. |
| Sign | `0x41` | `0xA0` | After Nonce `0x43`, same wake session. |
| Verify | `0x45` | `0x03` Validate, `0x20` Stored Verify | Gotcha 4. |
| AES | `0x51` | `0x00` encrypt | Requires data zone locked — Gotcha 3. |

Status bytes in responses: `0x00` success, `0x03` parse/execution error
(wrong opcode, wrong state), `0x0F` execution failure (refused write,
invalidated key, bad authorization). A valid CRC on an error response
means the chip understood you and said no — believe it, and do not retry
the same frame hoping for a different answer.

## 8. Operating rules that kept us out of trouble

- **Reads are free; writes, locks, and key operations need an explicit
  go, per operation, per chip.** No standing permission.
- **Stage everything, pin every file by SHA-256, verify the staging
  independently before the go.** The provisioner checks its prerequisites
  and refuses to open the bus if anything is off — gates before hardware,
  always.
- **Sign authorizations offline.** The parent private key and its
  passphrase never enter the automation. Only signatures cross over.
- **Keep evidence.** Journal every frame and response, hash the evidence,
  copy it somewhere durable, and verify the copy. When something fails,
  the journal is how you learn instead of guessing.
- **A failed chip is data, not waste — but it is scrap.** Failed test
  articles are perfect for answering the next question (both of our open
  questions were settled on already-burned chips). They are never
  enrolled as collar chips.
- **Double-check before the one-shot.** Live chip identity, staged pins,
  digest recomputation, signature verification, target config, tool
  hashes. Ten minutes of checking is cheaper than a chip.

---

*Settled 2026-12-12: first fresh chip provisioned end-to-end under this
process, all 12 acceptance checks passing, pre-lock Validate included.*
