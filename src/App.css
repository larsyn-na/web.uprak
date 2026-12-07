import { useState, useEffect } from 'react'
import { supabase } from './supabaseClient'
import './App.css'

const materiTKJ = {
  AIJ: {
    judul: 'Administrasi Infrastruktur Jaringan (AIJ)',
    deskripsi: 'Mempelajari konfigurasi perangkat jaringan skala menengah hingga luas.',
    poin: [
      'VLAN (Virtual LAN): Membagi satu switch fisik menjadi beberapa jaringan logis.',
      'Routing Statis & Dinamis: Menghubungkan jaringan berbeda menggunakan router (OSPF, BGP, RIP).',
      'Firewall & NAT: Mengamankan lalu lintas jaringan serta menerjemahkan IP lokal ke IP publik.',
      'Manajemen Bandwidth: Mengatur batas kecepatan upload dan download pengguna (Simple Queue / Queue Tree).'
    ]
  },
  ASJ: {
    judul: 'Administrasi Sistem Jaringan (ASJ)',
    deskripsi: 'Fokus pada instalasi, pengelolaan, dan pemeliharaan sistem operasi server.',
    poin: [
      'Sistem Operasi Server: Instalasi dan konfigurasi dasar Linux Debian/Ubuntu Server.',
      'Web Server & Database: Mengelola Apache/Nginx serta MySQL/MariaDB untuk hosting aplikasi.',
      'DNS & DHCP Server: Menerjemahkan nama domain ke IP address (Bind9) dan pembagian IP otomatis.',
      'Mail & File Server: Konfigurasi layanan email (Postfix/Dovecot) dan berbagi file (Samba/FTP).'
    ]
  },
  TLJ: {
    judul: 'Teknologi Layanan Jaringan (TLJ)',
    deskripsi: 'Mempelajari komunikasi data, suara, dan video berbasis protokol jaringan.',
    poin: [
      'Komunikasi Data & VoIP: Pengiriman suara melalui jaringan IP menggunakan protokol SIP dan RTP.',
      'Softswitch (Asterisk/Briker): Membangun server sentral telepon IP (PBX) untuk ekstensi lokal.',
      'Bandwidth & Throughput: Analisis kebutuhan kapasitas jalur transmisi untuk layanan multimedia.',
      'Keamanan Layanan Jaringan: Penerapan enkripsi dan autentikasi pada komunikasi jaringan.'
    ]
  }
}

export default function App() {
  const [materiAktif, setMateriAktif] = useState('AIJ')
  const [catatan, setCatatan] = useState('')
  const [daftarCatatan, setDaftarCatatan] = useState([])
  const [loading, setLoading] = useState(false)

  const ambilCatatan = async () => {
    const { data, error } = await supabase
      .from('catatan_tkj')
      .select('*')
      .eq('materi', materiAktif)
      .order('id', { ascending: false })

    if (!error && data) {
      setDaftarCatatan(data)
    }
  }

  useEffect(() => {
    ambilCatatan()
  }, [materiAktif])

  const simpanCatatan = async (e) => {
    e.preventDefault()
    if (!catatan.trim()) return
    setLoading(true)

    const { error } = await supabase
      .from('catatan_tkj')
      .insert([{ materi: materiAktif, isi_catatan: catatan }])

    if (!error) {
      setCatatan('')
      ambilCatatan()
    } else {
      alert('Gagal menyimpan catatan: ' + error.message)
    }
    setLoading(false)
  }

  const dataSekarang = materiTKJ[materiAktif]

  return (
    <div className="container">
      <header className="header">
        <h1>Portal Belajar TKJ</h1>
        <p>Pilih mata pelajaran di bawah untuk membaca materi dan menyimpan catatan belajar.</p>
      </header>

      <nav className="menu-nav">
        {Object.keys(materiTKJ).map((kode) => (
          <button
            key={kode}
            className={`btn-menu ${materiAktif === kode ? 'aktif' : ''}`}
            onClick={() => setMateriAktif(kode)}
          >
            {kode}
          </button>
        ))}
      </nav>

      <main className="card-materi">
        <h2>{dataSekarang.judul}</h2>
        <p className="deskripsi">{dataSekarang.deskripsi}</p>
        <ul className="list-poin">
          {dataSekarang.poin.map((item, idx) => (
            <li key={idx}>{item}</li>
          ))}
        </ul>
      </main>

      <section className="card-catatan">
        <h3>Catatan Belajar ({materiAktif})</h3>
        <form onSubmit={simpanCatatan} className="form-catatan">
          <textarea
            rows="3"
            placeholder={`Tulis rangkuman atau perintah konfigurasi ${materiAktif} di sini...`}
            value={catatan}
            onChange={(e) => setCatatan(e.target.value)}
          />
          <button type="submit" disabled={loading}>
            {loading ? 'Menyimpan...' : 'Simpan Catatan'}
          </button>
        </form>

        <div className="daftar-catatan">
          {daftarCatatan.length === 0 ? (
            <p className="kosong">Belum ada catatan untuk materi {materiAktif}.</p>
          ) : (
            daftarCatatan.map((item) => (
              <div key={item.id} className="item-catatan">
                {item.isi_catatan}
              </div>
            ))
          )}
        </div>
      </section>
    </div>
  )
}
