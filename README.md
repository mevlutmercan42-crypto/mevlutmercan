# mevlutmercan
echo "# mevlutmercan" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/mevlutmercan42-crypto/mevlutmercan.git
git push -u origin main
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>İş Başvuru Formu</title>
    <style>
        body { font-family: sans-serif; line-height: 1.6; max-width: 800px; margin: 20px auto; padding: 20px; border: 1px solid #ccc; }
        h2 { text-align: center; color: #333; }
        .form-group { margin-bottom: 15px; }
        label { display: block; font-weight: bold; margin-bottom: 5px; }
        input[type="text"], input[type="date"], textarea, select { width: 100%; padding: 8px; box-sizing: border-box; }
        .radio-group { margin-bottom: 10px; }
        .question-box { background: #f9f9f9; padding: 15px; border-radius: 5px; margin-top: 20px; border: 1px solid #ddd; }
        button { background: #28a745; color: white; padding: 10px 20px; border: none; cursor: pointer; font-size: 16px; width: 100%; }
        button:hover { background: #218838; }
        .note { font-size: 0.85em; color: #666; font-style: italic; }
    </style>
</head>
<body>

    <h2>İŞ BAŞVURU FORMU</h2>

    <form id="cvForm">
        <div class="form-group">
            <label>Ad-Soyad: [cite: 1]</label>
            <input type="text" name="ad_soyad" required>
        </div>

        <div class="form-group">
            <label>Doğum Yeri ve Tarihi: [cite: 3, 4]</label>
            <div style="display: flex; gap: 10px;">
                <input type="text" name="dogum_yeri" placeholder="Doğum Yeri" style="flex: 2;">
                <input type="date" name="dogum_tarihi" style="flex: 1;">
            </div>
        </div>

        <div class="form-group">
            <label>Medeni Durumu: [cite: 5]</label>
            <input type="text" name="medeni_durum">
        </div>

        <div class="form-group">
            <label>İrtibat No: [cite: 6]</label>
            <input type="text" name="telefon" required>
        </div>

        <div class="form-group">
            <label>Ehliyet: [cite: 7]</label>
            <input type="text" name="ehliyet">
        </div>

        <div class="form-group">
            <label>Kendinizi birkaç cümle ile ifade eder misiniz? [cite: 8]</label>
            <textarea name="ozet" rows="3"></textarea>
        </div>

        <div class="form-group">
            <label>İş Tecrübeleri: [cite: 9]</label>
            <textarea name="is_tecrubesi" rows="4"></textarea>
        </div>

        <div class="form-group">
            <label>Eğitim Durumu (Son Okul / Bölüm / İlçe): [cite: 10]</label>
            <input type="text" name="egitim_bilgisi">
        </div>

        <div class="form-group">
            <label>Neden bu sektörü tercih ediyorsunuz? [cite: 11]</label>
            <textarea name="neden_sektor"></textarea>
        </div>

        <div class="form-group">
            <label>İkna kabiliyetinize güveniyor musunuz? [cite: 13]</label>
            <input type="text" name="ikna_kabiliyeti">
        </div>

        <div class="form-group">
            <label>Çalışma saati ve maaş beklentiniz: [cite: 14]</label>
            <input type="text" name="beklenti">
        </div>

        <div class="form-group">
            <label>Sigara kullanıyor musunuz? [cite: 15]</label>
            <div class="radio-group">
                <input type="radio" name="sigara" value="Hayır"> Hayır, kullanmıyorum.
                <input type="radio" name="sigara" value="Evet"> Evet (Günde <input type="text" style="width: 50px;" name="sigara_adet"> adet)
            </div>
            <p class="note"></p>
        </div>

        <div class="question-box">
            <h3>Genel Yetenek ve Bilgi Testi [cite: 17]</h3>
            
            <div class="form-group">
                <label>1. 101.30 TL faturası olan müşteri 200 TL verirse para üstü ne kadardır? </label>
                <input type="text" name="matematik_sorusu">
            </div>

            <div class="form-group">
                <label>2. 750 dk + 50 sms + 1 GB (1024 MB) isteyen müşteriye hangi paketi önerirsiniz? </label>
                <select name="paket_onerisi">
                    <option value="">Seçiniz</option>
                    <option value="850">850 Birim</option>
                    <option value="1500">1500 Birim</option>
                    <option value="2000">2000 Birim</option>
                    <option value="2500">2500 Birim</option>
                </select>
            </div>

            <div class="form-group">
                <label>3. Android nedir? [cite: 21]</label>
                <input type="radio" name="android_nedir" value="islemci"> İşlemci 
                <input type="radio" name="android_nedir" value="isletim_sistemi"> İşletim Sistemi 
                <input type="radio" name="android_nedir" value="ram"> Ram
            </div>

            <div class="form-group">
                <label>4. Megapiksel ne ile ilgilidir? [cite: 22]</label>
                <input type="radio" name="megapiksel" value="ram"> Ram 
                <input type="radio" name="megapiksel" value="islemci"> İşlemci 
                <input type="radio" name="megapiksel" value="kamera"> Kamera
            </div>
        </div>

        <div class="form-group" style="margin-top: 20px;">
            <label>Referanslar: [cite: 25]</label>
            <textarea name="referanslar"></textarea>
        </div>

        <button type="submit">BAŞVURUYU TAMAMLA VE GÖNDER</button>
    </form>

    <script>
        document.getElementById('cvForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = new FormData(this);
            const data = Object.fromEntries(formData.entries());
            
            console.log("Gönderilecek Veriler:", data);
            alert("Başvurunuz alındı! Veriler konsola yazdırıldı (onay mekanizması hazır).");
            
            // Burada fetch() veya axios ile kendi API'nize veriyi gönderebilirsiniz:
            /*
            fetch('https://siteniz.com/api/cv-kaydet', {
                method: 'POST',
                body: JSON.stringify(data)
            });
            */
        });
    </script>
</body>
</html>
