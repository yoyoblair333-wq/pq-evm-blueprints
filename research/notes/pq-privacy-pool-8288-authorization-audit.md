# PqPrivacyPool8288: what a verifier acceptance actually authorizes, and why the IV-C blueprint nodes cannot hold as written

Track `pq-evm-blueprints`, Challenge IV-C (`BOUNTIES.md` L109) and the `W3B.MaliciousBuilder8288Sound` node (README L52). This is a non-formal audit note. It reads the pool, the verifier it trusts and the Lean blueprint together. It finds four gaps between what the pool assumes and what the code guarantees, and one statement-level defect in each blueprint node. An included script checks every claim against the pinned sources.

## Pins

`MuncleUscles/pq-evm-blueprints` main `62577ac8`, `baselines/evm-leanpcs-verifier/`:

- `contracts/PqPrivacyPool8288.sol` (the "pool")
- `contracts/LeanPcs8288Verifier.sol` (the "verifier")
- `lean/WhirVerifierSpec.lean` (the "spec")
- `src/soundness.mjs`

All four files last changed in `c16c8e9d`. Line numbers refer to these files.

## F1. Acceptance proves a property of a hash, not of the claims

The pool settles a spend once the verifier's transient `depsHash` equals `keccak256(prefix ‖ claim96 ‖ suffix)` (pool L163-174), or once the claim was indexed under it (L176). The pool therefore treats "the verifier accepted `depsHash`" as "every claim under `depsHash` is a valid privacy-circuit statement".

The verifier does not establish that:

- `_verifyWhirCalldata` receives only `depsHash`, `claimCount`, `profileId` and the proof (L134-139). It never sees a claim.
- The two public values are `yPub0` and `yPub1`, each equal to `sampleFp5(keccak("8288-pub0"/"8288-pub1" ‖ depsHash ‖ claimCount))` (L543-550).
- The initial sumcheck claim is `yPub0 + gPub·yPub1 + γ0·yOod0` (L588-591).
- The final check multiplies by `wTotal`, whose public part is `(1 + α0(gPub − 1))·∏_{i≥1}(1 − αi)` (L810-813). That equals `eq(0,α) + gPub·eq(e1,α)`; the script checks this identity on 100 random points.

So an accepting transcript shows that the committed table `T` is close to a Reed–Solomon codeword with `T[0] = yPub0` and `T[e1] = yPub1`, together with the prover's own out-of-domain value. For **every** `depsHash` the table `yPub0·δ0 + yPub1·δe1` meets these constraints. An honest WHIR prover, the one that produced `vectors.json`, therefore produces an accepting proof for any `depsHash`, including one built from a claim nobody proved.

The resulting attack:

1. Encode a spend with fresh `nf0` and `nf1`, `feeValue = totalPoolBalance`, and the current root and epoch.
2. Prove `depsHash = keccak256(claim96)` with `claimCount = 1` under MCA-128.
3. Call `spend2In2Out` with empty prefix and suffix in the same transaction.

Every check in L147-176 passes and the pool is emptied. The README already says the baseline measures "standalone WHIR PCS opening verification", not an inner guest verifier (README L42). The finding is that the pool, its artifact (`leanSpec.blueprintNodes`) and IV-C still use that acceptance as claim authorization.

## F2. Profile downgrade: the pool accepts an 18-bit proof

`verify8288BatchProfile` accepts `profileId` 0, 1 or 2 (L120). It writes the same slot `0x8288` for each (L126) and records the profile in `0x828a`. The pool never reads that slot: the string `verifiedProfileId` does not occur in the pool. Profile 0 is `M1_TOY`: `mu0 = 12`, queries `[4, 3, 2]`, 16 PoW bits (L511-518).

The repository's own calculator (`soundness.mjs`, ported in the script) gives M1-Toy **21.81 bits** under MCA and **18.44 bits** under Johnson. MCA-128 gets 128.22 bits. So even after F1 is fixed, an attacker can skip the 128-bit profile by calling `verify8288BatchProfile(…, 0, …)`. The fix is one line in the pool: require `verifiedProfileId()` to be in an allow-list. Alternatively, the verifier can write `0x8288` only for a 128-bit profile.

## F3. The withdrawal recipient is not bound

`claim96` is `vkHash(32) ‖ pool(20) ‖ 0x00000004(4) ‖ keccak(root, nf0, nf1, cm0, cm1, feeValue)(32) ‖ epoch(8)` (L112-130). `feeRecipient` is a free argument of `spend2In2Out` (L134-146), and `address(0)` pays `msg.sender` (L191). Anyone who sees a pending spend can copy its proof and witnesses, substitute their own recipient and front-run it, because the claim, `depsHash` and the proof are unchanged. Tornado-style pools bind the recipient and relayer fee as public inputs for this reason. The recipient (and any relayer fee) belongs in `preimageHash`.

## F4. Two blueprint nodes are false or empty as stated

- **`W3B_MaliciousBuilder8288Sound` (spec L151-160) is false for every `keccak`.** `DepClaim96` fields are unsized `ByteArray`s (L31-37; "32 bytes" appears only in a comment). The claim `inj = {c1 with vkHash := c1.vkHash ++ c1.account, account := []}` differs from `c1` but serializes to the same bytes. With an empty prefix and suffix, the node's inequality fails against `depsHashOf [c1]`, and no hash collision is involved.
  - With sized fields the statement is still false. The node quantifies over all `prefix`/`suffix` byte strings. Slicing `ser c1 ++ ser c2` at offset 48 yields a third claim, distinct from both, whose serialization sits inside the verified bytes. The pool blocks this one only through its `% 96` check (L164), which the node omits.
  - A provable restatement needs fixed field widths, 96-byte-aligned prefixes, and (by F1) a hypothesis that `depsHash` acceptance implies claim validity. The current bytecode cannot discharge that hypothesis.
- **`W3B_PqPrivacyPoolConservation` (L172-182) is a tautology.** Its conclusion `st'.nullifiers nf0 = true ∧ st'.nullifiers nf1 = true` is its fifth hypothesis (L179), so the node says nothing about the pool. The top theorem (L202-207) is `⟨hBuilder, hPool⟩`. In addition, `specVerify8288Batch` (L127-129) accepts every nonempty proof, so `W3B_VerifierBytecodeRefinement` against it would certify a verifier that checks nothing. A conservation statement needs per-note values: today `depositedAmountByIndex` is written (pool L103) but never read.

## What IV-C should state instead

1. Acceptance must be tied to claims. Either the WHIR statement encodes each claim's circuit validity, or the pool verifies the inner proof of the claim's `vkHash`.
2. The pool must require a 128-bit profile.
3. The spend claim must commit to the recipient and fee.
4. The nodes need sized `DepClaim96` fields, aligned prefixes, and a conservation property over note values, not over the nullifier flags it assumes.

## Self-check

- The verifier's argument list and the public-value derivation were re-read at L134-139 and L543-550.
- `wTotal` was expanded by hand for `μ = 2`: `(1 + α0(g − 1))(1 − α1) = (1 − α0)(1 − α1) + g·α0(1 − α1)`.
- `21.81` and `18.44` match `vectors.json` `whirProfiles.M1_TOY`.
- The `feeRecipient` reach was traced from L134 to L191.

## Limitations and strongest counter-argument

- **Counter-argument:** the pool is a gas blueprint, the verifier is openly a PCS benchmark, and nobody would deploy them as they are. I agree they are not deployed. That is why this is reported in the track. But IV-C pays for proving these exact nodes about this exact code. As F4 shows, the nodes are either unprovable or vacuous, and by F1-F3 the code would fail any meaningful version of them.
- F1 relies on WHIR completeness for the chosen table. I did not run a prover or execute an attack; the argument rests on the verifier's code and the calculator.
- The soundness bits are the repository's own estimates, not proved bounds.
- Pool gas and the rest of the WHIR code are out of scope. They are covered by open PRs #17, #19-#21, #24, #26 and #27.

## Reproduction

Save the block below as `pool_audit.py` and run `python3 -I pool_audit.py <checkout>/baselines/evm-leanpcs-verifier` (standard library only). It prints the bits and `PASS`.

```python
import sys, random, math
B = sys.argv[1]
pool = open(B + '/contracts/PqPrivacyPool8288.sol').read()
ver = open(B + '/contracts/LeanPcs8288Verifier.sol').read()
# F2: one transient slot for every profile, and the pool never reads the profile.
assert 'if (profileId > PROFILE_JOHNSON_128) revert InvalidProfile();' in ver      # 0, 1, 2 all accepted
assert ver.count('tstore(SLOT_DEPS_HASH, depsHash)') == 1 and 'function verify8288BatchProfile' in ver
assert 'verifiedProfileId' not in pool and 'verifiedDepsHash()' in pool
assert '// M1_TOY: mu0=12, finalVars=0, pow=16, q=[4,3,2]' in ver and 'mstore(0xa80, 240)' in ver
L = 5 * math.log2(2130706433)
def bits(mu0, doms, qs, pw, fv, k=4):            # port of src/soundness.mjs evaluateWhirSoundness
    mca = jo = 0.0
    for r, (dm, q) in enumerate(zip(doms, qs)):
        mu = mu0 - k * r; lri = dm - mu
        sz = 2**-(L - (k + dm)) + 2**-(L - mu) + 2**-(L - math.log2(2 * k))
        mca += 2**-(q * lri + pw) + sz; jo += 2**-(q * 0.5 * lri + pw) + sz
    if fv: mca += 2**-(L - math.log2(2 * fv)); jo += 2**-(L - math.log2(2 * fv))
    return round(-math.log2(mca), 2), round(-math.log2(jo), 2)
toy, mca = bits(12, [15, 11, 7], [4, 3, 2], 16, 0), bits(18, [21, 18, 15], [36, 27, 22], 22, 6)
print('M1-Toy (MCA, Johnson) bits:', toy, ' MCA-128:', mca); assert toy == (21.81, 18.44) and mca[0] == 128.22
# F1: the public weight (verifier L810-813) is eq(0,a) + g*eq(e1,a); any targets y0, y1 are met.
p = 2130706433; rnd = random.Random(8288)
for _ in range(100):
    mu = 12; a = [rnd.randrange(p) for _ in range(mu)]; g = rnd.randrange(p)
    w = (1 + a[0] * (g - 1)) % p
    for i in range(1, mu): w = w * (1 - a[i]) % p
    eq0 = math.prod(1 - x for x in a) % p; eq1 = a[0] * math.prod(1 - x for x in a[1:]) % p
    assert w == (eq0 + g * eq1) % p
y0, y1 = rnd.randrange(p), rnd.randrange(p)
T = [0] * 2**12; T[0], T[1] = y0, y1             # index bit 0 is variable 0
assert sum(T[x] * (1 if x == 0 else g if x == 1 else 0) for x in range(4096)) % p == (y0 + g * y1) % p
assert 'claims' not in ver.split('function _verifyWhirCalldata')[1].split(') internal')[0]
# F3: the spend claim does not take feeRecipient (pool L112-130).
sig = pool.split('function encodeSpendDepClaim96(')[1].split(')')[0]
assert 'feeRecipient' not in sig and 'feeRecipient' in pool.split('function spend2In2Out(')[1].split(')')[0]
# F4: unsized fields and unaligned prefixes refute W3B_MaliciousBuilder8288Sound for every keccak.
ser = lambda c: c[0] + c[1] + c[2].to_bytes(4, 'big') + c[3] + c[4].to_bytes(8, 'big')   # spec L40-44
c1 = (bytes(range(32)), bytes(range(40, 60)), 4, bytes(range(100, 132)), 7)
inj = (c1[0] + c1[1], b'', 4, c1[3], 7)
assert inj != c1 and ser(inj) == ser(c1)
c2 = (bytes(32), bytes(20), 4, bytes(32), 9); s = ser(c1) + ser(c2)
mis = (s[48:80], s[80:100], int.from_bytes(s[100:104], 'big'), s[104:136], int.from_bytes(s[136:144], 'big'))
assert mis not in (c1, c2) and s[:48] + ser(mis) + s[144:] == s
print('PASS')
```
