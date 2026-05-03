import tkinter as tk
from tkinter import messagebox, ttk, simpledialog
import json
import os
import time
import threading
import datetime

# --- RENK PALETİ ---
BG_COLOR = "#1e1e2e"          # Koyu Arka Plan
SIDEBAR_COLOR = "#181825"     # Daha Koyu Menü
TEXT_COLOR = "#cdd6f4"        # Açık Metin
ACCENT_GREEN = "#a6e3a1"      # Neon Yeşil (Vurgu)
ACCENT_BLUE = "#89b4fa"       # Elektrik Mavisi (Vurgu)
CARD_COLOR = "#313244"        # Kutucuk Arka Planı
RED_COLOR = "#f38ba8"         # Kırmızı (Hata/Durdur)

# Veri Dosyası (Tüm kullanıcılar ve verileri burada tutulacak)
DATA_FILE = "student_hub_data.json"

# --- VERİ YÖNETİMİ ---
def veriyi_yukle():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    return {} # Boş veri tabanı

def veriyi_kaydet(veri):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(veri, f, ensure_ascii=False, indent=4)

veritabanı = veriyi_yukle()
mevcut_kullanici = None # Giriş yapan kişiyi tutar

# ==========================================================
# --- BÖLÜM 1: GİRİŞ VE KAYIT SİSTEMİ (AUTHENTICATION) ---
# ==========================================================
class AuthWindow:
    def __init__(self, root):
        self.root = root
        self.root.title("Student Hub v1.0 - Giriş")
        self.root.geometry("400x500")
        self.root.configure(bg=BG_COLOR)
        
        # Stil Ayarı
        self.style = ttk.Style()
        self.style.theme_use("clam")
        self.style.configure("TLabel", background=BG_COLOR, foreground=TEXT_COLOR, font=("Arial", 11))
        self.style.configure("TButton", background=ACCENT_BLUE, foreground=BG_COLOR, font=("Arial", 10, "bold"))
        self.style.map("TButton", background=[("active", ACCENT_GREEN)])

        # Başlık
        tk.Label(root, text="STUDENT HUB", font=("Arial", 24, "bold"), fg=ACCENT_GREEN, bg=BG_COLOR).pack(pady=40)
        
        # Giriş Alanları
        tk.Label(root, text="Kullanıcı Adı:", bg=BG_COLOR, fg=TEXT_COLOR).pack()
        self.entry_user = tk.Entry(root, font=("Arial", 12), bd=0, highlightthickness=1, highlightbackground=CARD_COLOR)
        self.entry_user.pack(pady=10)
        
        tk.Label(root, text="Şifre:", bg=BG_COLOR, fg=TEXT_COLOR).pack()
        self.entry_pass = tk.Entry(root, show="*", font=("Arial", 12), bd=0, highlightthickness=1, highlightbackground=CARD_COLOR)
        self.entry_pass.pack(pady=10)
        
        # Butonlar
        tk.Button(root, text="GİRİŞ YAP", command=self.giris_yap, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 10, "bold"), width=20, pady=8, bd=0).pack(pady=20)
        tk.Button(root, text="KAYIT OL", command=self.kayit_ol, bg=CARD_COLOR, fg=ACCENT_GREEN, font=("Arial", 9), width=20, bd=0).pack()

    def giris_yap(self):
        global mevcut_kullanici
        user = self.entry_user.get()
        pas = self.entry_pass.get()
        
        if user in veritabanı and veritabanı[user]["sifre"] == pas:
            mevcut_kullanici = user
            self.root.destroy() # Giriş penceresini kapat
            main_app = tk.Tk()
            StudentHubDashboard(main_app)
            main_app.mainloop()
        else:
            messagebox.showerror("Hata", "Hatalı kullanıcı adı veya şifre!")

    def kayit_ol(self):
        user = self.entry_user.get()
        pas = self.entry_pass.get()
        
        if not user or not pas:
            messagebox.showwarning("Uyarı", "Lütfen tüm alanları doldurun.")
            return

        if user in veritabanı:
            messagebox.showerror("Hata", "Bu kullanıcı adı zaten alınmış.")
        else:
            veritabanı[user] = {
                "sifre": pas,
                "quick_tasks": [],
                "notes": "Buraya notlarını alabilirsin...",
                "calendar_events": {
                    "Pzt": [], "Sal": [], "Çar": [], "Per": [], "Cum": [], "Cmt": [], "Paz": []
                }
            }
            veriyi_kaydet(veritabanı)
            messagebox.showinfo("Başarılı", "Kayıt tamamlandı! Giriş yapabilirsiniz.")

# ==========================================================
# --- BÖLÜM 2: ANA DASHBOARD UYGULAMASI ---
# ==========================================================
class StudentHubDashboard:
    def __init__(self, root):
        self.root = root
        self.root.title(f"Student Hub Pro v1.0 - Hoş geldin, {mevcut_kullanici}!")
        self.root.geometry("1100x750")
        self.root.configure(bg=BG_COLOR)
        
        self.kullanici_verisi = veritabanı[mevcut_kullanici]
        self.pomodoro_thread = None
        self.is_pomodoro_running = False

        self.arayuz_olustur()

    def arayuz_olustur(self):
        # --- 1. SOL SIDEBAR (MENÜ) ---
        sidebar = tk.Frame(self.root, bg=SIDEBAR_COLOR, width=150)
        sidebar.pack(side="left", fill="y")
        
        tk.Label(sidebar, text="HUB", font=("Arial", 18, "bold"), fg=ACCENT_GREEN, bg=SIDEBAR_COLOR).pack(pady=30)
        
        # Sekme Butonları
        for text in ["Dashboard", "Calendar", "Stats", "Settings"]:
            color = ACCENT_BLUE if text == "Dashboard" else TEXT_COLOR
            tk.Button(sidebar, text=text, fg=color, bg=SIDEBAR_COLOR, font=("Arial", 10), bd=0, pady=10).pack(fill="x", padx=10)

        # Çıkış Butonu
        tk.Button(sidebar, text="ÇIKIŞ YAP", command=self.cikis_yap, fg=RED_COLOR, bg=SIDEBAR_COLOR, font=("Arial", 9, "bold"), bd=0).pack(side="bottom", pady=20)

        # --- ANA İÇERİK ALANI ---
        self.main_content = tk.Frame(self.root, bg=BG_COLOR)
        self.main_content.pack(side="left", fill="both", expand=True, padx=20, pady=20)
        
        # --- ÜST PANEL (WELCOME) ---
        header = tk.Frame(self.main_content, bg=BG_COLOR)
        header.pack(fill="x")
        
        tk.Label(header, text=f"WELCOME, {mevcut_kullanici.upper()}!", font=("Segoe UI", 24, "bold"), fg="white", bg=BG_COLOR).pack(side="left")
        
        bugun = datetime.date.today().strftime("%d %B %Y")
        tk.Label(header, text=bugun, font=("Segoe UI", 12), fg=TEXT_COLOR, bg=BG_COLOR).pack(side="right", pady=(15,0))

        # --- ORTA ALAN: HAFTALIK GRID ---
        grid_frame = tk.Frame(self.main_content, bg=BG_COLOR)
        grid_frame.pack(fill="both", expand=True, pady=20)
        
        for i, gun in enumerate(self.kullanici_verisi["calendar_events"].keys()):
            tk.Label(grid_frame, text=gun, font=("Arial", 11, "bold"), fg=ACCENT_GREEN, bg=BG_COLOR).grid(row=0, column=i, sticky="nsew", padx=2, pady=5)
            
            column_frame = tk.Frame(grid_frame, bg=CARD_COLOR, highlightthickness=1, highlightbackground=ACCENT_BLUE, width=120, height=200)
            column_frame.grid(row=1, column=i, sticky="nsew", padx=2)
            
            tk.Button(column_frame, text="+ Ekle", bg=CARD_COLOR, fg=ACCENT_GREEN, font=("Arial", 8), bd=0, 
                      command=lambda g=gun: self.etkinlik_ekle(g)).pack(pady=5)
            
            for event in self.kullanici_verisi["calendar_events"][gun]:
                # Etkinlikleri tutan alt çerçeve
                event_frame = tk.Frame(column_frame, bg="#414559")
                event_frame.pack(pady=2, fill="x", padx=2)
                
                tk.Label(event_frame, text=event, bg="#414559", fg="white", font=("Arial", 8), anchor="w").pack(side="left", fill="x", expand=True)
                
                # Silme Butonu
                tk.Button(event_frame, text="x", bg="#414559", fg=RED_COLOR, bd=0, 
                          font=("Arial", 8, "bold"), cursor="hand2",
                          command=lambda g=gun, e=event: self.etkinlik_sil(g, e)).pack(side="right")

        for i in range(7): grid_frame.columnconfigure(i, weight=1)
        grid_frame.rowconfigure(1, weight=1)

        # --- ALT ALAN: POMODORO & QUICK TASKS ---
        bottom_frame = tk.Frame(self.main_content, bg=BG_COLOR, height=200)
        bottom_frame.pack(fill="x")

        # 1. Quick Tasks
        tasks_frame = tk.Frame(bottom_frame, bg=CARD_COLOR, padx=15, pady=15, width=400)
        tasks_frame.pack(side="left", fill="both", expand=True, padx=(0, 10))
        
        tk.Label(tasks_frame, text="Quick Tasks", font=("Arial", 12, "bold"), fg=ACCENT_GREEN, bg=CARD_COLOR).pack(anchor="w")
        self.entry_task = tk.Entry(tasks_frame, font=("Arial", 10), bd=0, highlightthickness=1, highlightbackground="#414559")
        self.entry_task.pack(side="top", fill="x", pady=5)
        tk.Button(tasks_frame, text="Ekle", command=self.gorev_ekle, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 9, "bold"), bd=0).pack()

        self.listbox_tasks = tk.Listbox(tasks_frame, bg=CARD_COLOR, fg="white", font=("Arial", 10), bd=0, selectbackground=ACCENT_GREEN)
        self.listbox_tasks.pack(fill="both", expand=True, pady=5)
        tk.Button(tasks_frame, text="Sil", command=self.gorev_sil, bg=RED_COLOR, fg="white", font=("Arial", 9), bd=0).pack()

        for task in self.kullanici_verisi["quick_tasks"]: self.listbox_tasks.insert(tk.END, task)

        # 2. Pomodoro
        pomo_frame = tk.Frame(bottom_frame, bg=CARD_COLOR, padx=15, pady=15, width=250)
        pomo_frame.pack(side="left", fill="both", padx=(0, 10))
        
        tk.Label(pomo_frame, text="Pomodoro", font=("Arial", 12, "bold"), fg=ACCENT_GREEN, bg=CARD_COLOR).pack()
        self.lbl_pomo = tk.Label(pomo_frame, text="25:00", font=("Segoe UI", 30, "bold"), fg=ACCENT_BLUE, bg=CARD_COLOR)
        self.lbl_pomo.pack(pady=10)
        
        btn_pomo_frame = tk.Frame(pomo_frame, bg=CARD_COLOR)
        btn_pomo_frame.pack()
        tk.Button(btn_pomo_frame, text="▶ Başlat", command=self.pomodoro_toggle, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 9, "bold"), bd=0, padx=10).pack(side="left", padx=5)
        tk.Button(btn_pomo_frame, text="↺ Sıfırla", command=self.pomodoro_reset, bg=RED_COLOR, fg="white", font=("Arial", 9), bd=0, padx=10).pack(side="left", padx=5)

        # 3. Notes
        notes_frame = tk.Frame(bottom_frame, bg=CARD_COLOR, padx=15, pady=15, width=250)
        notes_frame.pack(side="left", fill="both")
        
        tk.Label(notes_frame, text="Notes", font=("Arial", 12, "bold"), fg=ACCENT_GREEN, bg=CARD_COLOR).pack(anchor="w")
        self.txt_notes = tk.Text(notes_frame, font=("Arial", 10), bg=CARD_COLOR, fg=TEXT_COLOR, bd=0, width=30, height=8)
        self.txt_notes.pack(fill="both", expand=True, pady=5)
        self.txt_notes.insert(tk.END, self.kullanici_verisi["notes"])
        tk.Button(notes_frame, text="Kaydet", command=self.notları_kaydet, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 9, "bold"), bd=0).pack()

    # ==========================================================
    # --- BÖLÜM 3: FONKSİYONEL MANTIK VE VERİ KAYDI ---
    # ==========================================================
    def gorev_ekle(self):
        task = self.entry_task.get()
        if task:
            self.listbox_tasks.insert(tk.END, task)
            self.kullanici_verisi["quick_tasks"].append(task)
            veriyi_kaydet(veritabanı)
            self.entry_task.delete(0, tk.END)

    def gorev_sil(self):
        try:
            index = self.listbox_tasks.curselection()[0]
            task = self.listbox_tasks.get(index)
            self.listbox_tasks.delete(index)
            self.kullanici_verisi["quick_tasks"].remove(task)
            veriyi_kaydet(veritabanı)
        except: pass

    def notları_kaydet(self):
        self.kullanici_verisi["notes"] = self.txt_notes.get("1.0", tk.END).strip()
        veriyi_kaydet(veritabanı)
        messagebox.showinfo("Başarılı", "Notlar kaydedildi.")

    def etkinlik_ekle(self, gun):
        event = simpledialog.askstring("Yeni Etkinlik", f"{gun} günü için etkinlik giriniz:")
        if event:
            self.kullanici_verisi["calendar_events"][gun].append(event)
            veriyi_kaydet(veritabanı)
            self.ekrani_yenile()

    def etkinlik_sil(self, gun, etkinlik_metni):
        if messagebox.askyesno("Silme Onayı", f"'{etkinlik_metni}' etkinliğini silmek istiyor musunuz?"):
            self.kullanici_verisi["calendar_events"][gun].remove(etkinlik_metni)
            veriyi_kaydet(veritabanı)
            self.ekrani_yenile()

    def ekrani_yenile(self):
        self.root.destroy()
        yeni_root = tk.Tk()
        StudentHubDashboard(yeni_root)
        yeni_root.mainloop()

    def pomodoro_toggle(self):
        if not self.is_pomodoro_running:
            self.is_pomodoro_running = True
            self.pomodoro_thread = threading.Thread(target=self.pomodoro_sayac)
            self.pomodoro_thread.start()
        else:
            self.is_pomodoro_running = False

    def pomodoro_sayac(self):
        toplam_saniye = 25 * 60
        while toplam_saniye > 0 and self.is_pomodoro_running:
            dakika, saniye = divmod(toplam_saniye, 60)
            zaman_str = f"{dakika:02d}:{saniye:02d}"
            self.lbl_pomo.config(text=zaman_str)
            time.sleep(1)
            toplam_saniye -= 1
        
        if toplam_saniye == 0:
            messagebox.showinfo("Pomodoro", "Odaklanma seansı bitti! Mola zamanı.")
            self.lbl_pomo.config(text="25:00")
            self.is_pomodoro_running = False

    def pomodoro_reset(self):
        self.is_pomodoro_running = False
        self.lbl_pomo.config(text="25:00")

    def cikis_yap(self):
        self.root.destroy()
        auth_app = tk.Tk()
        AuthWindow(auth_app)
        auth_app.mainloop()

# --- UYGULAMA BAŞLANGICI ---
if __name__ == "__main__":
    auth_app = tk.Tk()
    AuthWindow(auth_app)
    auth_app.mainloop()import tkinter as tk
from tkinter import messagebox, ttk, simpledialog
import json
import os
import time
import threading
import datetime

# --- RENK PALETİ ---
BG_COLOR = "#1e1e2e"          # Koyu Arka Plan
SIDEBAR_COLOR = "#181825"     # Daha Koyu Menü
TEXT_COLOR = "#cdd6f4"        # Açık Metin
ACCENT_GREEN = "#a6e3a1"      # Neon Yeşil (Vurgu)
ACCENT_BLUE = "#89b4fa"       # Elektrik Mavisi (Vurgu)
CARD_COLOR = "#313244"        # Kutucuk Arka Planı
RED_COLOR = "#f38ba8"         # Kırmızı (Hata/Durdur)

# Veri Dosyası (Tüm kullanıcılar ve verileri burada tutulacak)
DATA_FILE = "student_hub_data.json"

# --- VERİ YÖNETİMİ ---
def veriyi_yukle():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    return {} # Boş veri tabanı

def veriyi_kaydet(veri):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(veri, f, ensure_ascii=False, indent=4)

veritabanı = veriyi_yukle()
mevcut_kullanici = None # Giriş yapan kişiyi tutar

# ==========================================================
# --- BÖLÜM 1: GİRİŞ VE KAYIT SİSTEMİ (AUTHENTICATION) ---
# ==========================================================
class AuthWindow:
    def __init__(self, root):
        self.root = root
        self.root.title("Student Hub v1.0 - Giriş")
        self.root.geometry("400x500")
        self.root.configure(bg=BG_COLOR)
        
        # Stil Ayarı
        self.style = ttk.Style()
        self.style.theme_use("clam")
        self.style.configure("TLabel", background=BG_COLOR, foreground=TEXT_COLOR, font=("Arial", 11))
        self.style.configure("TButton", background=ACCENT_BLUE, foreground=BG_COLOR, font=("Arial", 10, "bold"))
        self.style.map("TButton", background=[("active", ACCENT_GREEN)])

        # Başlık
        tk.Label(root, text="STUDENT HUB", font=("Arial", 24, "bold"), fg=ACCENT_GREEN, bg=BG_COLOR).pack(pady=40)
        
        # Giriş Alanları
        tk.Label(root, text="Kullanıcı Adı:", bg=BG_COLOR, fg=TEXT_COLOR).pack()
        self.entry_user = tk.Entry(root, font=("Arial", 12), bd=0, highlightthickness=1, highlightbackground=CARD_COLOR)
        self.entry_user.pack(pady=10)
        
        tk.Label(root, text="Şifre:", bg=BG_COLOR, fg=TEXT_COLOR).pack()
        self.entry_pass = tk.Entry(root, show="*", font=("Arial", 12), bd=0, highlightthickness=1, highlightbackground=CARD_COLOR)
        self.entry_pass.pack(pady=10)
        
        # Butonlar
        tk.Button(root, text="GİRİŞ YAP", command=self.giris_yap, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 10, "bold"), width=20, pady=8, bd=0).pack(pady=20)
        tk.Button(root, text="KAYIT OL", command=self.kayit_ol, bg=CARD_COLOR, fg=ACCENT_GREEN, font=("Arial", 9), width=20, bd=0).pack()

    def giris_yap(self):
        global mevcut_kullanici
        user = self.entry_user.get()
        pas = self.entry_pass.get()
        
        if user in veritabanı and veritabanı[user]["sifre"] == pas:
            mevcut_kullanici = user
            self.root.destroy() # Giriş penceresini kapat
            main_app = tk.Tk()
            StudentHubDashboard(main_app)
            main_app.mainloop()
        else:
            messagebox.showerror("Hata", "Hatalı kullanıcı adı veya şifre!")

    def kayit_ol(self):
        user = self.entry_user.get()
        pas = self.entry_pass.get()
        
        if not user or not pas:
            messagebox.showwarning("Uyarı", "Lütfen tüm alanları doldurun.")
            return

        if user in veritabanı:
            messagebox.showerror("Hata", "Bu kullanıcı adı zaten alınmış.")
        else:
            veritabanı[user] = {
                "sifre": pas,
                "quick_tasks": [],
                "notes": "Buraya notlarını alabilirsin...",
                "calendar_events": {
                    "Pzt": [], "Sal": [], "Çar": [], "Per": [], "Cum": [], "Cmt": [], "Paz": []
                }
            }
            veriyi_kaydet(veritabanı)
            messagebox.showinfo("Başarılı", "Kayıt tamamlandı! Giriş yapabilirsiniz.")

# ==========================================================
# --- BÖLÜM 2: ANA DASHBOARD UYGULAMASI ---
# ==========================================================
class StudentHubDashboard:
    def __init__(self, root):
        self.root = root
        self.root.title(f"Student Hub Pro v1.0 - Hoş geldin, {mevcut_kullanici}!")
        self.root.geometry("1100x750")
        self.root.configure(bg=BG_COLOR)
        
        self.kullanici_verisi = veritabanı[mevcut_kullanici]
        self.pomodoro_thread = None
        self.is_pomodoro_running = False

        self.arayuz_olustur()

    def arayuz_olustur(self):
        # --- 1. SOL SIDEBAR (MENÜ) ---
        sidebar = tk.Frame(self.root, bg=SIDEBAR_COLOR, width=150)
        sidebar.pack(side="left", fill="y")
        
        tk.Label(sidebar, text="HUB", font=("Arial", 18, "bold"), fg=ACCENT_GREEN, bg=SIDEBAR_COLOR).pack(pady=30)
        
        # Sekme Butonları
        for text in ["Dashboard", "Calendar", "Stats", "Settings"]:
            color = ACCENT_BLUE if text == "Dashboard" else TEXT_COLOR
            tk.Button(sidebar, text=text, fg=color, bg=SIDEBAR_COLOR, font=("Arial", 10), bd=0, pady=10).pack(fill="x", padx=10)

        # Çıkış Butonu
        tk.Button(sidebar, text="ÇIKIŞ YAP", command=self.cikis_yap, fg=RED_COLOR, bg=SIDEBAR_COLOR, font=("Arial", 9, "bold"), bd=0).pack(side="bottom", pady=20)

        # --- ANA İÇERİK ALANI ---
        self.main_content = tk.Frame(self.root, bg=BG_COLOR)
        self.main_content.pack(side="left", fill="both", expand=True, padx=20, pady=20)
        
        # --- ÜST PANEL (WELCOME) ---
        header = tk.Frame(self.main_content, bg=BG_COLOR)
        header.pack(fill="x")
        
        tk.Label(header, text=f"WELCOME, {mevcut_kullanici.upper()}!", font=("Segoe UI", 24, "bold"), fg="white", bg=BG_COLOR).pack(side="left")
        
        bugun = datetime.date.today().strftime("%d %B %Y")
        tk.Label(header, text=bugun, font=("Segoe UI", 12), fg=TEXT_COLOR, bg=BG_COLOR).pack(side="right", pady=(15,0))

        # --- ORTA ALAN: HAFTALIK GRID ---
        grid_frame = tk.Frame(self.main_content, bg=BG_COLOR)
        grid_frame.pack(fill="both", expand=True, pady=20)
        
        for i, gun in enumerate(self.kullanici_verisi["calendar_events"].keys()):
            tk.Label(grid_frame, text=gun, font=("Arial", 11, "bold"), fg=ACCENT_GREEN, bg=BG_COLOR).grid(row=0, column=i, sticky="nsew", padx=2, pady=5)
            
            column_frame = tk.Frame(grid_frame, bg=CARD_COLOR, highlightthickness=1, highlightbackground=ACCENT_BLUE, width=120, height=200)
            column_frame.grid(row=1, column=i, sticky="nsew", padx=2)
            
            tk.Button(column_frame, text="+ Ekle", bg=CARD_COLOR, fg=ACCENT_GREEN, font=("Arial", 8), bd=0, 
                      command=lambda g=gun: self.etkinlik_ekle(g)).pack(pady=5)
            
            for event in self.kullanici_verisi["calendar_events"][gun]:
                # Etkinlikleri tutan alt çerçeve
                event_frame = tk.Frame(column_frame, bg="#414559")
                event_frame.pack(pady=2, fill="x", padx=2)
                
                tk.Label(event_frame, text=event, bg="#414559", fg="white", font=("Arial", 8), anchor="w").pack(side="left", fill="x", expand=True)
                
                # Silme Butonu
                tk.Button(event_frame, text="x", bg="#414559", fg=RED_COLOR, bd=0, 
                          font=("Arial", 8, "bold"), cursor="hand2",
                          command=lambda g=gun, e=event: self.etkinlik_sil(g, e)).pack(side="right")

        for i in range(7): grid_frame.columnconfigure(i, weight=1)
        grid_frame.rowconfigure(1, weight=1)

        # --- ALT ALAN: POMODORO & QUICK TASKS ---
        bottom_frame = tk.Frame(self.main_content, bg=BG_COLOR, height=200)
        bottom_frame.pack(fill="x")

        # 1. Quick Tasks
        tasks_frame = tk.Frame(bottom_frame, bg=CARD_COLOR, padx=15, pady=15, width=400)
        tasks_frame.pack(side="left", fill="both", expand=True, padx=(0, 10))
        
        tk.Label(tasks_frame, text="Quick Tasks", font=("Arial", 12, "bold"), fg=ACCENT_GREEN, bg=CARD_COLOR).pack(anchor="w")
        self.entry_task = tk.Entry(tasks_frame, font=("Arial", 10), bd=0, highlightthickness=1, highlightbackground="#414559")
        self.entry_task.pack(side="top", fill="x", pady=5)
        tk.Button(tasks_frame, text="Ekle", command=self.gorev_ekle, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 9, "bold"), bd=0).pack()

        self.listbox_tasks = tk.Listbox(tasks_frame, bg=CARD_COLOR, fg="white", font=("Arial", 10), bd=0, selectbackground=ACCENT_GREEN)
        self.listbox_tasks.pack(fill="both", expand=True, pady=5)
        tk.Button(tasks_frame, text="Sil", command=self.gorev_sil, bg=RED_COLOR, fg="white", font=("Arial", 9), bd=0).pack()

        for task in self.kullanici_verisi["quick_tasks"]: self.listbox_tasks.insert(tk.END, task)

        # 2. Pomodoro
        pomo_frame = tk.Frame(bottom_frame, bg=CARD_COLOR, padx=15, pady=15, width=250)
        pomo_frame.pack(side="left", fill="both", padx=(0, 10))
        
        tk.Label(pomo_frame, text="Pomodoro", font=("Arial", 12, "bold"), fg=ACCENT_GREEN, bg=CARD_COLOR).pack()
        self.lbl_pomo = tk.Label(pomo_frame, text="25:00", font=("Segoe UI", 30, "bold"), fg=ACCENT_BLUE, bg=CARD_COLOR)
        self.lbl_pomo.pack(pady=10)
        
        btn_pomo_frame = tk.Frame(pomo_frame, bg=CARD_COLOR)
        btn_pomo_frame.pack()
        tk.Button(btn_pomo_frame, text="▶ Başlat", command=self.pomodoro_toggle, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 9, "bold"), bd=0, padx=10).pack(side="left", padx=5)
        tk.Button(btn_pomo_frame, text="↺ Sıfırla", command=self.pomodoro_reset, bg=RED_COLOR, fg="white", font=("Arial", 9), bd=0, padx=10).pack(side="left", padx=5)

        # 3. Notes
        notes_frame = tk.Frame(bottom_frame, bg=CARD_COLOR, padx=15, pady=15, width=250)
        notes_frame.pack(side="left", fill="both")
        
        tk.Label(notes_frame, text="Notes", font=("Arial", 12, "bold"), fg=ACCENT_GREEN, bg=CARD_COLOR).pack(anchor="w")
        self.txt_notes = tk.Text(notes_frame, font=("Arial", 10), bg=CARD_COLOR, fg=TEXT_COLOR, bd=0, width=30, height=8)
        self.txt_notes.pack(fill="both", expand=True, pady=5)
        self.txt_notes.insert(tk.END, self.kullanici_verisi["notes"])
        tk.Button(notes_frame, text="Kaydet", command=self.notları_kaydet, bg=ACCENT_BLUE, fg=BG_COLOR, font=("Arial", 9, "bold"), bd=0).pack()

    # ==========================================================
    # --- BÖLÜM 3: FONKSİYONEL MANTIK VE VERİ KAYDI ---
    # ==========================================================
    def gorev_ekle(self):
        task = self.entry_task.get()
        if task:
            self.listbox_tasks.insert(tk.END, task)
            self.kullanici_verisi["quick_tasks"].append(task)
            veriyi_kaydet(veritabanı)
            self.entry_task.delete(0, tk.END)

    def gorev_sil(self):
        try:
            index = self.listbox_tasks.curselection()[0]
            task = self.listbox_tasks.get(index)
            self.listbox_tasks.delete(index)
            self.kullanici_verisi["quick_tasks"].remove(task)
            veriyi_kaydet(veritabanı)
        except: pass

    def notları_kaydet(self):
        self.kullanici_verisi["notes"] = self.txt_notes.get("1.0", tk.END).strip()
        veriyi_kaydet(veritabanı)
        messagebox.showinfo("Başarılı", "Notlar kaydedildi.")

    def etkinlik_ekle(self, gun):
        event = simpledialog.askstring("Yeni Etkinlik", f"{gun} günü için etkinlik giriniz:")
        if event:
            self.kullanici_verisi["calendar_events"][gun].append(event)
            veriyi_kaydet(veritabanı)
            self.ekrani_yenile()

    def etkinlik_sil(self, gun, etkinlik_metni):
        if messagebox.askyesno("Silme Onayı", f"'{etkinlik_metni}' etkinliğini silmek istiyor musunuz?"):
            self.kullanici_verisi["calendar_events"][gun].remove(etkinlik_metni)
            veriyi_kaydet(veritabanı)
            self.ekrani_yenile()

    def ekrani_yenile(self):
        self.root.destroy()
        yeni_root = tk.Tk()
        StudentHubDashboard(yeni_root)
        yeni_root.mainloop()

    def pomodoro_toggle(self):
        if not self.is_pomodoro_running:
            self.is_pomodoro_running = True
            self.pomodoro_thread = threading.Thread(target=self.pomodoro_sayac)
            self.pomodoro_thread.start()
        else:
            self.is_pomodoro_running = False

    def pomodoro_sayac(self):
        toplam_saniye = 25 * 60
        while toplam_saniye > 0 and self.is_pomodoro_running:
            dakika, saniye = divmod(toplam_saniye, 60)
            zaman_str = f"{dakika:02d}:{saniye:02d}"
            self.lbl_pomo.config(text=zaman_str)
            time.sleep(1)
            toplam_saniye -= 1
        
        if toplam_saniye == 0:
            messagebox.showinfo("Pomodoro", "Odaklanma seansı bitti! Mola zamanı.")
            self.lbl_pomo.config(text="25:00")
            self.is_pomodoro_running = False

    def pomodoro_reset(self):
        self.is_pomodoro_running = False
        self.lbl_pomo.config(text="25:00")

    def cikis_yap(self):
        self.root.destroy()
        auth_app = tk.Tk()
        AuthWindow(auth_app)
        auth_app.mainloop()

# --- UYGULAMA BAŞLANGICI ---
if __name__ == "__main__":
    auth_app = tk.Tk()
    AuthWindow(auth_app)
    auth_app.mainloop() bu kodu sunum halinde nasıl anlatırım