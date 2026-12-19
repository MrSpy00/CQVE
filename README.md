# CQVE (Experimental / Educational Cryptography Exercise)

> **UYARI / WARNING:** Bu proje **yalnızca eğitim ve deneysel amaçlı** yazılmış özel bir şifreleme denemesidir. **Production ortamında, gerçek veri güvenliği veya hassas iletişim için KULLANMAYIN.** Gerçek uygulamalar için AES-GCM, ChaCha20-Poly1305 ve Argon2id gibi standart, doğrulanmış kütüphaneleri (`cryptography`, `libsodium`, OpenMLS vb.) kullanın.
>
> *This repository is an **experimental, educational exercise** (late 2025). **Do NOT use it in production** or for real confidentiality. Use audited standard primitives such as AES-GCM, ChaCha20-Poly1305, and Argon2id instead.*

![Status](https://img.shields.io/badge/Status-Experimental%20%2F%20Educational-orange.svg)
![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg)
![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)

<p>
  <a href="#turkce"><img src="assets/flag_tr.svg" alt="Türkçe" width="22" height="15" valign="middle" /> <strong>Türkçe</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="#english"><img src="assets/flag_gb.svg" alt="English" width="22" height="15" valign="middle" /> <strong>English</strong></a>
</p>

---

<a id="turkce"></a>
## <img src="assets/flag_tr.svg" alt="Türkçe" width="28" height="19" valign="middle" /> Türkçe

### Nedir / Ne Değildir?

`CQVE.py`, kriptografik yapı taşlarını (blok şifreleme turları, permütasyon, tuzlama ve Encrypt-then-MAC) sıfırdan Python ile denemek amacıyla yazılmış bir CLI prototipidir. Kod içindeki sınıf ve metot isimleri ("Quantum Vortex", "Lattice", "Fluid Diffusion") erken dönem deneysel adlandırmalardır; gerçekte kuantum dirençli kafes (lattice) veya kaos matematiği içermez.

### Kodun Gerçekte Uyguladığı Yapı (`CQVE.py`)

| Bileşen | Kodda Gerçekte Kullanılan Yöntem | Güvenlik Notu |
|---|---|---|
| **Anahtar Türetme (KDF)** | Tek geçiş `SHAKE-256(SHA3-512(password + salt + timestamp))` | PBKDF2/Argon2 iterasyonu veya bellek zorluğu yoktur; parola tahmin saldırılarına açıktır. |
| **Blok Dönüşümü** | 64-bit bloklar üzerinde 64 turlu Feistel ağı (`rotl5 * 2654435761`) | Eğitim amaçlı özel round fonksiyonudur; standart blok şifrelerin (AES) yerini tutmaz. |
| **Akış Katmanı (`_lattice_transform`)** | Lineer Eşlenik Üreteç (LCG: `(k * 1664525 + 1013904223) % 256`) ile toplamsal bayt kaydırma | Kafes kriptografisi değildir; LCG kriptografik olarak güvenli değildir. |
| **Permütasyon (`_fluid_diffusion`)** | `random.Random(seed).shuffle(indices)` (Mersenne Twister) | `random` modülü CSPRNG değildir; yalnızca bayt yer değiştirme (transpozisyon) yapar. |
| **Bütünlük & Tuzlama** | `os.urandom(32)` salt + şifreli metin üzerinde `HMAC-SHA3-512` (`hmac.compare_digest`) | Standart Encrypt-then-MAC yaklaşımıdır. |

### Kurulum ve Çalıştırma (Yalnızca İnceleme / Test İçin)

Harici bağımlılık gerektirmez, Python 3 standart kütüphaneleriyle çalışır:

```bash
git clone https://github.com/MrSpy00/CQVE.git
cd CQVE
python CQVE.py
```

*Not: Proje erken dönem bir öğrenme çalışmasıdır. Güncel kriptografi kullanımı için standart OpenMLS, Double Ratchet ve AES-256-GCM kullanan [veilanon](https://github.com/MrSpy00/veilanon) projesine bakabilirsiniz.*

### Lisans ve Bağlantılar

- Lisans: [MIT](LICENSE)
- Geliştirici: [MrSpy00](https://github.com/MrSpy00)
- Web: [aegissoft.com.tr](https://aegissoft.com.tr)

---

<a id="english"></a>
## <img src="assets/flag_gb.svg" alt="English" width="28" height="19" valign="middle" /> English

### What It Is and What It Is Not

`CQVE.py` is a CLI prototype written to explore cryptographic building blocks (block cipher rounds, permutation, salting and Encrypt-then-MAC) from scratch in Python. The class and method names in the code ("Quantum Vortex", "Lattice", "Fluid Diffusion") are early experimental labels; the code does not contain quantum-resistant lattice cryptography or chaos mathematics.

### What the Code Actually Implements (`CQVE.py`)

| Component | Actual Method Used | Security Note |
|---|---|---|
| **Key Derivation (KDF)** | Single-pass `SHAKE-256(SHA3-512(password + salt + timestamp))` | No PBKDF2/Argon2 iteration count or memory hardness; exposed to password-guessing attacks. |
| **Block Transformation** | 64-round Feistel network on 64-bit blocks (`rotl5 * 2654435761`) | Custom educational round function; not a replacement for standard block ciphers such as AES. |
| **Stream Layer (`_lattice_transform`)** | Linear Congruential Generator (LCG: `(k * 1664525 + 1013904223) % 256`) additive byte shift | Not lattice cryptography; an LCG is not cryptographically secure. |
| **Permutation (`_fluid_diffusion`)** | `random.Random(seed).shuffle(indices)` (Mersenne Twister) | The `random` module is not a CSPRNG; it only transposes byte positions. |
| **Integrity & Salting** | `os.urandom(32)` salt + `HMAC-SHA3-512` over ciphertext (`hmac.compare_digest`) | Standard Encrypt-then-MAC pattern. |

### Setup and Run (Review / Testing Only)

No external dependencies; it runs with the Python 3 standard library:

```bash
git clone https://github.com/MrSpy00/CQVE.git
cd CQVE
python CQVE.py
```

*Note: This is an early learning exercise. For current cryptography usage, see the [veilanon](https://github.com/MrSpy00/veilanon) project, which uses standard OpenMLS, Double Ratchet and AES-256-GCM.*

### License and Links

- License: [MIT](LICENSE)
- Author: [MrSpy00](https://github.com/MrSpy00)
- Web: [aegissoft.com.tr](https://aegissoft.com.tr)
