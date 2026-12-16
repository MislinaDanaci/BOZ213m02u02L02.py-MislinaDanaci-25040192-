# İyileştirilmiş Sezar Şifresi

Kullanıcıdan alınan bir metni, 1 ile 25 arasında belirlenen kaydırma (shift) değerine göre şifreleyen basit bir Python uygulamasıdır.

## Özellikler

- **Girdi Doğrulama:** Kaydırma değerinin 1–25 aralığında bir tam sayı olmasını zorunlu kılar; hatalı girişlerde kullanıcıyı uyararak tekrar değer ister.
- **Harf Duyarlılığı:** Büyük harfleri büyük, küçük harfleri küçük harf olarak korur.
- **Karakter Koruma:** Sayılar, boşluklar ve noktalama işaretleri gibi alfabetik olmayan karakterlere dokunmaz.

## Kullanım

1. Bilgisayarınızda Python 3 yüklü olduğundan emin olun.
2. Dosyayı terminal veya komut satırı üzerinden çalıştırın:

```bash
python main.py
```

## Örnek Çalışma

**Girdi:**
```text
Mesaj girin: abcxyzABCxyz 123
Şifre shift (kaydırma) değerini girin (1..25): 2
```

**Çıktı:**
```text
cdezabCDEzab 123
```
