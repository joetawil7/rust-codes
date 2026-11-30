# Zodiac installer — commit 1a483bd

Layered Game-finding architecture:
- Level 1+2: FindGameByKlass (multi-candidate klass iteration + chain validation)
- Legacy fallback: FindGameInstance (UnityEntry walk)
- Level 3: FindGameViaGOMWalk (Unity native scene graph)
- Runtime fallback: views-fallback (ESP uninterrupted during resolve)

SHA256: 779c6e8b9415ee4bbf1d4c23c57ec18167899889c0430a6f6db8ef06d27d8552
Size: 102918755 bytes
