import tkinter as tk
import random
import datetime # 7. dersin kütüphanesi

# Oyun Değişkenleri
score = 0
game_active = True
# Oyunun biteceği zamanı hesaplıyoruz (Şu an + 30 saniye)
end_time = datetime.datetime.now() + datetime.timedelta(seconds=30)

def update_timer():
    global game_active
    
    # 1. Kalan süreyi hesapla
    now = datetime.datetime.now()
    remaining = (end_time - now).total_seconds()
    
    if remaining > 0:
        # Süre bitmediyse güncelle
        lbl_timer.config(text=f"Kalan Süre: {int(remaining)} sn")
        root.after(1000, update_timer) # 1 saniye sonra tekrar çalıştır
    else:
        # Süre bitti
        game_active = False
        lbl_timer.config(text="Süre Bitti!", fg="red")
        btn.config(text=f"OYUN BİTTİ! Skor: {score}", state="disabled")

def on_click():
    global score
    if game_active:
        score += 1
        btn.config(text=f"Skor: {score}")
        btn.config(bg=random.choice(["red", "blue", "green", "orange"]))

# --- Arayüz ---
root = tk.Tk()
root.title("30 Saniye Yarışı")
root.geometry("300x250")

lbl_timer = tk.Label(root, text="Süre: 30 sn", font=("Arial", 16))
lbl_timer.pack(pady=10)

btn = tk.Button(root, text="Başla!", font=("Arial", 14), command=on_click)
btn.pack(expand=True, fill="both")

# Zamanlayıcıyı başlat
update_timer()

root.mainloop()
