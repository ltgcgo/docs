# Encryption & Hashing

## Encryption
Allowed encryption algorithms (and operation modes) are listed below. While actual recommendations are marked in bold, order of each entry does not imply preference, and decisions must be also made with strength and availability in mind. Constant-time implementations are an absolute requirement.

This documentation does not include encryption system designs, refer to relevant materials before designing encryption systems. Due to threats like LLM-assisted cryptography analysis towards the end of 2026, which caused various intelligence agencies like NSA to suddenly tighten their security requirements, asymmetric encryption algorithms below the 192-bit (or 128-bit for certain algorithms due to adoption reasons, namely RSA and ElGamal) comparable security strength are no longer recommended, resulting in the strikethroughs.

### Symmetric
<div class="table-wrapper"><table>
	<thead><tr>
		<td>Algorithm</td>
		<td>Size</td>
		<td>Mode</td>
	</tr></thead>
	<tbody><tr>
		<td><b>XChacha20</b></td>
		<td rowspan=2><b>256</b></td>
		<td rowspan=2>Poly1305</td>
	</tr><tr>
		<td>Chacha20</td>
	</tr><tr>
		<td>Threefish</td>
		<td>256, 512,<br/>1024</td>
		<td rowspan=4>GCM-SIV, <b>GCM</b>,<br/>CTR-HMAC</td>
	</tr><tr>
		<td><b>AES</b></td>
		<td rowspan=3><s>128</s>, <b>192</b>,<br/>256</td>
	</tr><tr>
		<td>Twofish</td>
	</tr><tr>
		<td>Serpent</td>
	</tr></tbody>
</table></div>

- XChacha20 allows 192-bit nonce, while Chacha20 only allows 64-bit nonce (or 96-bit in the IETF variant).
- Do not ever reuse nonce, as such misuse will cripple security.
- Message authentication is required implicitly, as we did not list any operation mode without message authentication.
- Read the [general purpose hashing](#general-purpose) section for a list of recommended hashing algorithms for HMAC.
- Symmetric keys should be rotated at least once every 90 days despite the industry norm of 180, with duration shortened more and more with increased data confidentiality. Leaked symmetric keys should be revoked as soon as possible, and ephemeral keys that expire on session finishes are recommended.
- Avoid using symmetric ciphers with less than 192-bit comparative key size if possible, as Grover's algorithm may half the security of 128-bit keys down to effectively 64-bit, reducing brute-forcing to be further within reach.

### Asymmetric
<div class="table-wrapper"><table>
	<thead><tr>
		<td>Field</td>
		<td title="Is it post-quantum?">PQ?</td>
		<td>Algo­rithm</td>
		<td>Size/strength</td>
	</tr></thead>
	<tbody><tr>
		<td rowspan=4>Key</td>
		<td rowspan=2>✓</td>
		<td><b>ML-KEM</b><br/>(CRYSTALS-<br/>Kyber)</td>
		<td><s>512</s>, <b>768</b>, 1024</td>
	</tr><tr>
		<td>HQC</td>
		<td><s>128</s>, <b>192</b>, 256</td>
	</tr><tr>
		<td rowspan=2>✕</td>
		<td><b>X448</b></td>
		<td>224</td>
	</tr><tr>
		<td><s>X25519</s></td>
		<td><s>128</s></td>
	</tr><tr>
		<td rowspan=5>Signa­ture</td>
		<td rowspan=3>✓</td>
		<td><b>ML-DSA</b><br/>(CRYSTALS-<br/>Dilithium)</td>
		<td><s>44</s>, <b>65</b>, 87</td>
	</tr><tr>
		<td>SLH-DSA<br/>(SPHINCS+)</td>
		<td>SHA-2/SHAKE, <b>s</b>/f:<br/><s>128</s>, <b>192</b>, 256</td>
	</tr><tr>
		<td>FALCON</td>
		<td><s>512</s>, <s>512-P</s>,<br/><b>1024</b>, 1024-P</td>
	</tr><tr>
		<td rowspan=2>✕</td>
		<td><b>Ed448</b></td>
		<td>224</td>
	</tr><tr>
		<td><s>Ed25519</s></td>
		<td><s>128</s></td>
	</tr><tr>
		<td rowspan=3>Both</td>
		<td rowspan=3>✕</td>
		<td><b>NIST P</b></td>
		<td><s>256</s>, <b>384</b>, 521</td>
	</tr><tr>
		<td>RSA</td>
		<td rowspan=2><s>1024</s>, <s>2048</s>, <b>3072</b>, 4096</td>
	</tr><tr>
		<td>ElGamal</td>
	</tr></tbody>
</table></div>

- Apart from HQC waiting NIST finalization, all PQ algorithms have been formally published by NIST.
- Combine PQ with non-PQ asymmetric algorithms, in case either is broken.
- [Brainpool](https://www.rfc-editor.org/info/rfc5639/) isn't yet as understood by us as the listed choices, hence its absence.

## Hashing
Recommended hashing algorithms are listed below. While actual recommendations are marked in bold, order of each entry does not imply preference, and decisions must be also made with strength and availability in mind.

Read the [general purpose hashing](#general-purpose) section for hashing algorithms recommended for key deriviation constructions.

### General-purpose
<div class="table-wrapper"><table>
	<thead><tr>
		<td>Algorithm</td>
		<td>Configuration</td>
	</tr></thead>
	<tbody><tr>
		<td>SHA2</td>
		<td><s>256</s>, <s>512/256</s>,<br/><b>384</b>, 512</td>
	</tr><tr>
		<td>SHA3</td>
		<td><s>224</s>, <s>256</s>, <b>384</b>, 512</td>
	</tr><tr>
		<td>BLAKE2</td>
		<td><b>BLAKE2b</b>, 1~<b>48</b>~64 B<br/><s>BLAKE2s</s>, 1~<b>32</b> B</td>
	</tr><tr>
		<td><s>BLAKE3</s></td>
		<td><s>Any</s>, <s>256</s></td>
	</tr></tbody>
</table></div>

- K12, Keccak, cSHAKE, SHAKE and TurboSHAKE aren't yet as understood by us as the listed choices, hence their absence.

### Secret deriviation
While higher costs increase security, it will impact performance. Balance your parameters based on your need, and benchmark whenever unsure.

#### Argon2
- Mode: Prefer `argon2id`.
- Memory: At least 19 MiB, 64 MiB recommended.
- Iteration: At least 2, 3 recommended.
- Parallelism: At least 1, 4 recommended.

Sources:
1. [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106)
2. [OWASP Cheat Sheet - Password storage cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

#### Scrypt
- Space cost: At least 2<sup>16</sup>.
- Block size: At least 8 (1 KiB).
- Parallelism: At least 1.
- Output: 32 bytes.

#### Balloon
- Space cost: At least 32 (SHA2-256) or 16 (SHA2-512)
- Time cost: At least 2000 (SHA2-256) or 1000 (SHA2-512).
- Parallelism: At least 1.
- Output: 32 bytes.

## TLS
This section outlines how we utilize TLS encryption. We generally only recommend TLS 1.3, only falling back to TLS 1.2 when absolutely necessary.

### ECH
We currently do not utilize ECH directly on our servers. This is still a WIP.

### Hash
Whenever available, we will serve the certificate hash used for direct connections to our endpoints under [this URL](https://www.ltgc.cc/cert-sha256) for whoever requiring it. Exact certificate hash can be utilized to confirm if MITM attacks are observed.

### Authorities (CA)
We currently issue certificates from the following certificate authorities. Hashes of the utilized root certificates are up-to-date as of 7th March, 2026. All of our certificates are included in CT (certificate transparency) logs.

- [Amazon Trust Services](https://www.amazontrust.com/repository/)
  - `Amazon Root CA 1` (CS): `87dcd4dc74640a322cd205552506d1be64f12596258096544986b4850bc72706`
  - `Amazon Root CA 2` (CS): `8b358466d66126312120645a5875a6a57e3c81d98476a967604244254eac00f0`
  - `Amazon Root CA 3` (CS): `40c826fdb22ba32a2f9db4f94770f72b8b1da9c8ffda7b11e6f27af245c89b5e`
  - `Amazon Root CA 4` (CS): `543d9b7fc2a6471cd84fca52c2cf6159df83ebfcd88d8b08b5af3f88737f52e6`
- [Certainly](https://www.certainly.com/repository/)
  - `Certainly Intermediate R1` (CS): `fec41e32ca75c295a6240fa639d3abe3bfb5cb131d6690e2331a176bed2e5bd2`
  - `Certainly Intermediate E1` (CS): `3379233c434610c8eaa9361acbdd24c7d655409c6d680a8c2585ffda27011ee7`
- [Google Trust Services](https://pki.goog/repository/)
  - `GTS Root R1`: `d947432abde7b7fa90fc2e6b59101b1280e0e1c7e4e40fa3c6887fff57a7f4cf`
  - `GTS Root R1` (CS): `3ee0278df71fa3c125c4cd487f01d774694e6fc57e0cd94c24efd769133918e5`
  - `GTS Root R4`: `349dfa4058c5e263123b398ae795573c4e1313c83fe68f93556cd5e8031b3c7d`
  - `GTS Root R4` (CS): `76b27b80a58027dc3cf1da68dac17010ed93997d0b603e2fadbe85012493b5a7`
  - `WE1`: `1dfc1605fbad358d8bc844f76d15203fac9ca5c1a79fd4857ffaf2864fbebf96`
  - `WR1`: `b10b6f00e609509e8700f6d34687a2bfce38ea05a8fdf1cdc40c3a2a0d0d0e45`
- [Let's Encrypt](https://letsencrypt.org/certificates/)
  - `E7`: `54715420224c5b65beed018dc3940d7338c577e322d5488f633d8c6a8fed61b2`
  - `E7` (CS): `aeb1fd7410e83bc96f5da3c6a7c2c1bb836d1fa5cb86e708515890e428a8770b`
  - `E8`: `ac1274542267f17b525535b5563bf731febb182533b46a82dc869cb64eb528c0`
  - `E8` (CS): `83624fd338c8d9b023c18a67cb7a9c0519da43d11775b4c6cbdad45c3d997c52`
  - `ISRG Root X1`: `96bcec06264976f37460779acf28c5a7cfe8a3c0aae11a8ffcee05c0bddf08c6`
  - `R12`: `131fce7784016899a5a00203a9efc80f18ebbd75580717edc1553580930836ec`
  - `R13`: `d3b128216a843f8ef1321501f5df52a5df52939ee2c19297712cd3de4d419354`
- [Sectigo](https://www.sectigo.com/knowledge-base/detail/Sectigo-Root-Certificates)¹ ([additional roots](https://www.sectigo.com/resource-library/sectigo-root-intermediate-certificate-files))
  - `USERTrust RSA CA`: `e793c9b02fd8aa13e21c31228accb08119643b749c898964b1746d46c3d4cbd2`
- [SSL](https://www.ssl.com/repository/)¹
  - `EV Root CA RSA R2`: `2e7bf16cc22485a7bbe2aa8696750761b0ae39be3b2fe9d0cc6d4ef73491425c`

1. We do not interact with these CAs directly, only via Cloudflare.

Depending on the exact endpoint contacted for TLS connections, you may encounter different certificates being served. We currently use the following CAs for different endpoints, information up-to-date at the time of writing.

- Direct connection (clearnet PoP, Tor, I2P, Yggdrasil)
  - Google Trust Services: `GTS Root R1`, `WR1`
- BunnyCDN
  - Let's Encrypt: Unknown
- CacheFly
  - Let's Encrypt: Unknown
- Cloudflare
  - Google Trust Services: `GTS Root R4`, `WE1`
  - Let's Encrypt: Unknown
  - Sectigo: Unknown
  - SSL: Unknown
- CloudFront
  - Amazon Trust Services: `Amazon Root CA 1`
- Deno Deploy
  - Let's Encrypt: `E7`, `E8`
- Fastly
  - Certainly: `Certainly Intermediate R1`