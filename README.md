# Zodiac installer — commit 43aafca

**Full layered Game-finding architecture + working L3 GOM walk:**
- L1+L2: FindGameByKlass (multi-candidate klass + chain validation) — primary, 30-45s
- L2 fallback: FindGameInstance (UnityEntry walk)
- L3: FindGameViaGOMWalk — reads GOM at UnityPlayer+0x2230768 directly, **3ms resolve**
- Runtime: views-fallback for ESP continuity

SHA256: be19b9a2a7010a20c7115a0b07e09e08df0f65ad2b9d8f70068d1b5a75184304
Size:   102918243 bytes
