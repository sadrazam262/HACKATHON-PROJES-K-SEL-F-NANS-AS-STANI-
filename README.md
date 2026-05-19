# HACKATHON-PROJES-K-SEL-F-NANS-AS-STANI-
Yapay zeka destekli kişisel finans asistanı. Kullanıcıların gelir-gider takibi yapmasını, harcama analizlerini görüntülemesini ve bütçe önerileri almasını sağlar. Finansal verileri analiz ederek tasarruf ve planlama konusunda akıllı öneriler sunar.
import tkinter as tk
from tkinter import ttk, messagebox


def parse_float(value):
    try:
        return float(value.replace(',', '.'))
    except Exception:
        return None


class FinansAsistaniApp(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title('Kişisel Finans Asistanı')
        self.geometry('820x700')
        self.resizable(False, False)
        self.configure(bg='#111827')

        self._create_widgets()
        self._ekle_baslangic_kategorileri()

    def _create_widgets(self):
        baslik = tk.Label(self, text='Kişisel Finans Asistanı', font=('Segoe UI', 18, 'bold'), fg='#f9fafb', bg='#111827')
        baslik.pack(pady=(12, 6))

        aciklama = tk.Label(
            self,
            text='Gelirinizi, giderlerinizi ve hedefinizi girin. Sonra bütçe planınızı, tasarruf önerilerinizi ve analizlerinizi görün.',
            font=('Segoe UI', 10),
            fg='#d1d5db',
            bg='#111827',
            wraplength=780,
            justify='center'
        )
        aciklama.pack(pady=(0, 14))

        giris_frame = tk.Frame(self, bg='#111827')
        giris_frame.pack(fill='x', padx=16)

        self.gelir_entry = self._labeled_entry(giris_frame, 'Aylık net geliriniz (₺)', 0)
        self.hedef_adi_entry = self._labeled_entry(giris_frame, 'Birikim hedef adı', 1)
        self.hedef_tutar_entry = self._labeled_entry(giris_frame, 'Hedef tutar (₺)', 2)
        self.hedef_sure_entry = self._labeled_entry(giris_frame, 'Hedef süresi (ay)', 3)
        self.aliskanlik_entry = self._labeled_entry(giris_frame, 'Azaltmak istediğiniz harcama/alışkanlık', 4)

        kategori_baslik = tk.Label(self, text='Gider Kategorileri', font=('Segoe UI', 13, 'bold'), fg='#f9fafb', bg='#111827')
        kategori_baslik.pack(pady=(14, 6), anchor='w', padx=16)

        self.kategori_frame = tk.Frame(self, bg='#1f2937')
        self.kategori_frame.pack(fill='x', padx=16, pady=(0, 10))

        kontrol_frame = tk.Frame(self, bg='#111827')
        kontrol_frame.pack(fill='x', padx=16, pady=(0, 4))

        ekle_button = ttk.Button(kontrol_frame, text='Kategori Ekle', command=self._kategori_ekle)
        ekle_button.pack(side='left')

        hesapla_button = ttk.Button(kontrol_frame, text='Sonuçları Hesapla', command=self._hesapla)
        hesapla_button.pack(side='left', padx=10)

        temizle_button = ttk.Button(kontrol_frame, text='Temizle', command=self._temizle)
        temizle_button.pack(side='left')

        self.sonuc_text = tk.Text(self, width=98, height=17, wrap='word', bg='#111827', fg='#f8fafc', bd=0, padx=12, pady=12)
        self.sonuc_text.pack(padx=16, pady=(0, 16))
        self.sonuc_text.configure(state='disabled')

    def _labeled_entry(self, parent, label_text, row):
        label = tk.Label(parent, text=label_text, font=('Segoe UI', 10), fg='#d1d5db', bg='#111827')
        label.grid(row=row, column=0, sticky='w', pady=4)
        entry = ttk.Entry(parent, width=45)
        entry.grid(row=row, column=1, sticky='w', padx=(10, 0), pady=4)
        return entry

    def _ekle_baslangic_kategorileri(self):
        for _ in range(3):
            self._kategori_ekle()

    def _kategori_ekle(self):
        satir = tk.Frame(self.kategori_frame, bg='#1f2937')
        satir.pack(fill='x', pady=4)

        isim_entry = ttk.Entry(satir, width=38)
        isim_entry.insert(0, 'Kategori adı')
        isim_entry.pack(side='left', padx=(0, 10))

        tutar_entry = ttk.Entry(satir, width=24)
        tutar_entry.insert(0, 'Tutar ₺')
        tutar_entry.pack(side='left', padx=(0, 10))

        sil_button = ttk.Button(satir, text='Sil', command=satir.destroy)
        sil_button.pack(side='left')

    def _temizle(self):
        self.gelir_entry.delete(0, tk.END)
        self.hedef_adi_entry.delete(0, tk.END)
        self.hedef_tutar_entry.delete(0, tk.END)
        self.hedef_sure_entry.delete(0, tk.END)
        self.aliskanlik_entry.delete(0, tk.END)

        for child in self.kategori_frame.winfo_children():
            child.destroy()
        self._ekle_baslangic_kategorileri()

        self._yazdir('')

    def _yazdir(self, metin):
        self.sonuc_text.configure(state='normal')
        self.sonuc_text.delete('1.0', tk.END)
        self.sonuc_text.insert(tk.END, metin)
        self.sonuc_text.configure(state='disabled')

    def _hesapla(self):
        gelir = parse_float(self.gelir_entry.get())
        hedef_adi = self.hedef_adi_entry.get().strip() or 'Hedef'
        hedef_tutar = parse_float(self.hedef_tutar_entry.get())
        hedef_sure = parse_float(self.hedef_sure_entry.get())
        aliskanlik = self.aliskanlik_entry.get().strip()

        if gelir is None or gelir <= 0:
            messagebox.showwarning('Eksik Veri', 'Lütfen geçerli bir aylık gelir girin.')
            return
        if hedef_tutar is None or hedef_tutar <= 0:
            messagebox.showwarning('Eksik Veri', 'Lütfen geçerli bir hedef tutarı girin.')
            return
        if hedef_sure is None or hedef_sure <= 0:
            messagebox.showwarning('Eksik Veri', 'Lütfen hedef süresini ay cinsinden girin.')
            return

        giderler = []
        for satir in self.kategori_frame.winfo_children():
            entries = [child for child in satir.winfo_children() if isinstance(child, ttk.Entry)]
            if len(entries) != 2:
                continue
            isim = entries[0].get().strip()
            tutar = parse_float(entries[1].get())
            if isim and tutar is not None and tutar >= 0:
                giderler.append({'isim': isim, 'tutar': tutar})

        if not giderler:
            messagebox.showwarning('Eksik Veri', 'En az bir gider kategorisi girin.')
            return

        metin = self._hazirla_sonuc(gelir, giderler, hedef_adi, hedef_tutar, int(hedef_sure), aliskanlik)
        self._yazdir(metin)

    def _hazirla_sonuc(self, gelir, giderler, hedef_adi, hedef_tutar, hedef_sure, aliskanlik):
        toplam_gider = sum(k['tutar'] for k in giderler)
        kalan = gelir - toplam_gider
        hedef_aylik = hedef_tutar / max(hedef_sure, 1)
        tavsiye_tasarruf = gelir * 0.2
        harcama_kategorileri = sorted(giderler, key=lambda x: x['tutar'], reverse=True)

        satirlar = [
            '--- Bütçe Planı ---',
            f'Aylık gelir: ₺{gelir:,.2f}',
            f'Toplam gider: ₺{toplam_gider:,.2f}',
            f'Geriye kalan: ₺{kalan:,.2f}',
            f'Hedef: {hedef_adi} için ₺{hedef_tutar:,.2f} / {hedef_sure} ay',
            f'Aylık birikim ihtiyacı: ₺{hedef_aylik:,.2f}',
        ]

        if kalan < hedef_aylik:
            satirlar.append('Uyarı: Harcamalarınız hedef birikimine göre yüksek. Giderleri azaltmanız gerekli.')
        else:
            satirlar.append('Güzel! Mevcut gelir ve gider dağılımı hedef birikimine ulaşmak için yeterli olabilir.')

        satirlar.append('\n--- Gider Dağılımı ---')
        for k in harcama_kategorileri:
            oran = (k['tutar'] / gelir) * 100 if gelir else 0
            satirlar.append(f'• {k["isim"]}: ₺{k["tutar"]:,.2f} ({oran:.1f}% gelire karşılık)')

        satirlar.append('\n--- Tasarruf Önerileri ---')
        if tavsiye_tasarruf > kalan:
            satirlar.append(f'• Sağlıklı tasarruf için ayda en az ₺{tavsiye_tasarruf:,.2f} ayırın.')
            satirlar.append('• Bu hedefe ulaşmak için bazı giderleri azaltmanız gerekebilir.')
        else:
            satirlar.append(f'• Aylık en az ₺{tavsiye_tasarruf:,.2f} tasarruf etmeyi hedefleyin.')

        if aliskanlik:
            satirlar.append(f'• Azaltılabilecek: {aliskanlik}')

        en_buyuk = harcama_kategorileri[0]
        en_buyuk_oran = (en_buyuk['tutar'] / gelir) * 100 if gelir else 0
        satirlar.append('\n--- Neden Daha Fazla Harcadım? ---')
        satirlar.append(f'• En yüksek harcama: {en_buyuk["isim"]} (₺{en_buyuk["tutar"]:,.2f}, %{en_buyuk_oran:.1f})')
        if en_buyuk_oran > 30:
            satirlar.append('• Bu kategori harcamalarınızın önemli bir bölümünü oluşturuyor.')
        else:
            satirlar.append('• Harcamalarınız nispeten dengeli, yine de dikkatli olmak faydalı.')

        satirlar.append('\n--- 3 Ayda Tatil İçin Para Biriktirme ---')
        aylik_hedef = hedef_tutar / 3.0
        satirlar.append(f'• 3 ay için aylık gereken birikim: ₺{aylik_hedef:,.2f}')
        if kalan >= aylik_hedef:
            satirlar.append('• Mevcut bütçe bu hedef için yeterli olabilir.')
        else:
            satirlar.append('• 3 aylık hedef için giderleri azaltıp ek tasarruf yapmanız gerekiyor.')

        satirlar.append('\n--- Ek Öneriler ---')
        satirlar.append('• En yüksek gider kategorisini inceleyin ve azaltabileceğiniz tutarları not edin.')
        satirlar.append('• Abonelikleri, dışarıda yemeği veya eğlence harcamalarını gözden geçirin.')
        if kalan < 0:
            satirlar.append('• Giderler gelirinizin üzerinde; ilk önce bütçe dengesini kurun.')

        return '\n'.join(satirlar)


def main():
    app = FinansAsistaniApp()
    app.mainloop()


if __name__ == '__main__':
    main()
