export default function FollowMeLandingPage() {
  const leaderboard = [
    { name: "Ayşe", hobby: "Bisiklet", hours: 12, streak: 45 },
    { name: "Mehmet", hobby: "Fitness", hours: 10, streak: 31 },
    { name: "Elif", hobby: "Kitap", hours: 8, streak: 60 },
  ];

  const activities = [
    "Bisiklet Sürme",
    "Kitap Okuma",
    "Fitness",
    "Meditasyon",
    "Dil Öğrenme",
    "Kodlama",
  ];

  const premiumFeatures = [
    "Gelişmiş İstatistikler",
    "Özel Profil Tasarımı",
    "Reklamsız Kullanım",
    "Bülten Paylaşımı",
  ];

  const proFeatures = [
    "Etkinlik Oluşturma",
    "Topluluk Yönetimi",
    "Sponsorlu İçerik",
    "Analitik Panel",
  ];

  return (
    <div className="min-h-screen bg-gradient-to-b from-zinc-950 via-zinc-900 to-black text-white">
      <header className="px-8 py-6 flex items-center justify-between border-b border-zinc-800 sticky top-0 backdrop-blur-md bg-black/40 z-50">
        <div>
          <h1 className="text-3xl font-black tracking-wide">FOLLOWME</h1>
          <p className="text-zinc-400 text-sm">Hobi ve Kişisel Gelişim Platformu</p>
        </div>

        <nav className="hidden md:flex gap-8 text-sm text-zinc-300">
          <a href="#features" className="hover:text-white transition">Özellikler</a>
          <a href="#leaderboard" className="hover:text-white transition">Sıralama</a>
          <a href="#membership" className="hover:text-white transition">Üyelikler</a>
        </nav>

        <button className="bg-white text-black px-5 py-2 rounded-2xl font-semibold hover:scale-105 transition">
          Hemen Başla
        </button>
      </header>

      <section className="px-8 lg:px-20 py-20 grid lg:grid-cols-2 gap-12 items-center">
        <div>
          <div className="inline-flex items-center gap-2 bg-zinc-800 px-4 py-2 rounded-full text-sm mb-6">
            🔥 Streak Sistemi Aktif
          </div>

          <h2 className="text-5xl lg:text-7xl font-black leading-tight">
            Hobilerini
            <span className="block text-orange-400">Takip Et</span>
            Gelişimini Gör
          </h2>

          <p className="text-zinc-400 mt-6 text-lg leading-relaxed max-w-xl">
            FOLLOWME ile günlük aktivitilerini kaydet, streak oluştur,
            liderlik tablosunda yüksel ve topluluk etkinliklerine katıl.
          </p>

          <div className="flex gap-4 mt-10 flex-wrap">
            <button className="bg-orange-500 hover:bg-orange-400 transition px-6 py-3 rounded-2xl font-bold">
              Uygulamayı Keşfet
            </button>

            <button className="border border-zinc-700 hover:border-white transition px-6 py-3 rounded-2xl">
              Demo İzle
            </button>
          </div>

          <div className="grid grid-cols-3 gap-4 mt-14">
            <div className="bg-zinc-900 p-5 rounded-3xl border border-zinc-800">
              <div className="text-3xl font-black">50K+</div>
              <div className="text-zinc-400 text-sm mt-2">Aktivite</div>
            </div>

            <div className="bg-zinc-900 p-5 rounded-3xl border border-zinc-800">
              <div className="text-3xl font-black">10K+</div>
              <div className="text-zinc-400 text-sm mt-2">Kullanıcı</div>
            </div>

            <div className="bg-zinc-900 p-5 rounded-3xl border border-zinc-800">
              <div className="text-3xl font-black">365🔥</div>
              <div className="text-zinc-400 text-sm mt-2">Maks Streak</div>
            </div>
          </div>
        </div>

        <div className="relative">
          <div className="bg-zinc-900 border border-zinc-800 rounded-[32px] p-8 shadow-2xl">
            <div className="flex justify-between items-center mb-8">
              <div>
                <p className="text-zinc-400">Bugünkü Streak</p>
                <h3 className="text-5xl font-black mt-2">47 🔥</h3>
              </div>

              <div className="bg-orange-500/20 text-orange-400 px-4 py-2 rounded-2xl text-sm font-semibold">
                GOLD ROZET
              </div>
            </div>

            <div className="space-y-4">
              {activities.map((activity, index) => (
                <div
                  key={index}
                  className="bg-zinc-800 rounded-2xl p-4 flex items-center justify-between"
                >
                  <div>
                    <p className="font-semibold">{activity}</p>
                    <p className="text-zinc-400 text-sm">Bugünkü Aktivite</p>
                  </div>

                  <div className="text-green-400 font-bold">Tamamlandı ✓</div>
                </div>
              ))}
            </div>
          </div>
        </div>
      </section>

      <section id="features" className="px-8 lg:px-20 py-20">
        <div className="text-center mb-16">
          <h2 className="text-5xl font-black">Platform Özellikleri</h2>
          <p className="text-zinc-400 mt-4 text-lg">
            Motivasyon, topluluk ve gelişim odaklı modern sistem
          </p>
        </div>

        <div className="grid md:grid-cols-2 xl:grid-cols-4 gap-6">
          {[
            {
              title: "🔥 Streak Sistemi",
              desc: "Günlük aktivitilerini takip ederek süreklilik kazan.",
            },
            {
              title: "🏆 Haftalık Liderlik",
              desc: "Kategori bazlı sıralamaya gir ve ödüller kazan.",
            },
            {
              title: "⭐ Premium Üyelik",
              desc: "Özel profil, istatistik ve reklamsız deneyim.",
            },
            {
              title: "👥 Topluluk Sistemi",
              desc: "Etkinlikler oluştur ve topluluk yönet.",
            },
          ].map((feature, i) => (
            <div
              key={i}
              className="bg-zinc-900 border border-zinc-800 rounded-3xl p-8 hover:-translate-y-2 transition"
            >
              <h3 className="text-2xl font-bold mb-4">{feature.title}</h3>
              <p className="text-zinc-400 leading-relaxed">{feature.desc}</p>
            </div>
          ))}
        </div>
      </section>

      <section id="leaderboard" className="px-8 lg:px-20 py-20 bg-zinc-950/50">
        <div className="flex items-center justify-between flex-wrap gap-4 mb-12">
          <div>
            <h2 className="text-5xl font-black">Haftalık Liderlik</h2>
            <p className="text-zinc-400 mt-3">
              Ankara / Bisiklet kategorisi sıralaması
            </p>
          </div>

          <div className="bg-orange-500/10 border border-orange-500/20 text-orange-400 px-5 py-3 rounded-2xl font-semibold">
            Premium Ödül Aktif
          </div>
        </div>

        <div className="space-y-5">
          {leaderboard.map((user, index) => (
            <div
              key={index}
              className="bg-zinc-900 border border-zinc-800 rounded-3xl p-6 flex flex-col md:flex-row md:items-center justify-between gap-6"
            >
              <div className="flex items-center gap-5">
                <div className="w-16 h-16 rounded-2xl bg-orange-500 flex items-center justify-center text-2xl font-black text-black">
                  #{index + 1}
                </div>

                <div>
                  <h3 className="text-2xl font-bold">{user.name}</h3>
                  <p className="text-zinc-400">{user.hobby} Aktivitesi</p>
                </div>
              </div>

              <div className="flex gap-10">
                <div>
                  <p className="text-zinc-400 text-sm">Toplam Süre</p>
                  <p className="text-2xl font-bold">{user.hours} Saat</p>
                </div>

                <div>
                  <p className="text-zinc-400 text-sm">Streak</p>
                  <p className="text-2xl font-bold">{user.streak} 🔥</p>
                </div>
              </div>
            </div>
          ))}
        </div>
      </section>

      <section id="membership" className="px-8 lg:px-20 py-20">
        <div className="text-center mb-16">
          <h2 className="text-5xl font-black">Üyelik Paketleri</h2>
          <p className="text-zinc-400 mt-4 text-lg">
            Aktif oldukça daha fazla özellik kazan
          </p>
        </div>

        <div className="grid lg:grid-cols-2 gap-8">
          <div className="bg-zinc-900 border border-zinc-800 rounded-[32px] p-10">
            <div className="flex items-center justify-between">
              <h3 className="text-4xl font-black">PREMIUM</h3>
              <span className="bg-white text-black px-4 py-2 rounded-xl font-bold">
                TOP 3
              </span>
            </div>

            <p className="text-zinc-400 mt-5 leading-relaxed">
              Haftalık sıralamada ilk 3’e giren kullanıcılar için özel avantajlar.
            </p>

            <div className="space-y-4 mt-10">
              {premiumFeatures.map((item, index) => (
                <div
                  key={index}
                  className="bg-zinc-800 rounded-2xl p-4 flex items-center gap-3"
                >
                  <span>✓</span>
                  <span>{item}</span>
                </div>
              ))}
            </div>
          </div>

          <div className="bg-orange-500 text-black rounded-[32px] p-10 relative overflow-hidden">
            <div className="absolute top-0 right-0 bg-black text-white px-5 py-2 rounded-bl-3xl font-bold">
              EN POPÜLER
            </div>

            <div className="flex items-center justify-between">
              <h3 className="text-4xl font-black">PRO</h3>
              <span className="bg-black text-white px-4 py-2 rounded-xl font-bold">
                LİDER
              </span>
            </div>

            <p className="mt-5 leading-relaxed opacity-80">
              1 ay boyunca ilk 3’e giren kullanıcılar için topluluk liderliği araçları.
            </p>

            <div className="space-y-4 mt-10">
              {proFeatures.map((item, index) => (
                <div
                  key={index}
                  className="bg-black/10 rounded-2xl p-4 flex items-center gap-3"
                >
                  <span>✓</span>
                  <span>{item}</span>
                </div>
              ))}
            </div>
          </div>
        </div>
      </section>

      <section className="px-8 lg:px-20 py-24 text-center">
        <div className="bg-gradient-to-r from-orange-500 to-yellow-400 text-black rounded-[40px] p-14">
          <h2 className="text-5xl font-black leading-tight">
            Hobilerini Takip Etmeye
            <br />
            Bugün Başla
          </h2>

          <p className="mt-6 text-lg max-w-2xl mx-auto opacity-80">
            Süreklilik oluştur, topluluğa katıl ve gelişimini görünür hale getir.
          </p>

          <button className="mt-10 bg-black text-white px-8 py-4 rounded-2xl font-bold hover:scale-105 transition">
            FOLLOWME’ye Katıl
          </button>
        </div>
      </section>

      <footer className="border-t border-zinc-800 px-8 lg:px-20 py-10 flex flex-col md:flex-row justify-between gap-6 text-zinc-500">
        <div>
          <h3 className="text-white text-2xl font-black">FOLLOWME</h3>
          <p className="mt-2">Hobi ve kişisel gelişim takip sistemi</p>
        </div>

        <div className="flex gap-8 flex-wrap">
          <a href="#" className="hover:text-white">Instagram</a>
          <a href="#" className="hover:text-white">Discord</a>
          <a href="#" className="hover:text-white">Topluluk</a>
          <a href="#" className="hover:text-white">İletişim</a>
        </div>
      </footer>
    </div>
  );
}
