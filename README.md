# FBREF-Premier-league-2024-25-player-stats-dataset
Capstone Project: AI Data Analytics with IBM Granite Models
 [Kaggle Premier League Stats 2024/25] (https://www.kaggle.com/datasets/siddhrajthakor/fbref-premier-league-202425-player-stats-dataset/data)

Data-Driven Football: Analisis Statistik Pemain Premier League 2024/25 untuk Menilai Tren dan Performa 

Latar Belakang
Sepak bola modern semakin dipengaruhi oleh analisis data. Premier League, sebagai liga dengan nilai komersial dan kompetitif tertinggi di dunia, menjadi wadah ideal untuk melihat bagaimana data statistik dapat memberi gambaran baru mengenai kontribusi pemain, baik secara individu maupun kolektif. Dengan analisis ini, proyek akan menghubungkan angka-angka statistik dengan narasi sepak bola modern, misalnya tentang efisiensi penyerang, kreativitas gelandang, atau kontribusi bek dalam fase menyerang. Klub-klub elit Eropa kini tidak hanya mengandalkan intuisi pelatih, tetapi juga data statistik untuk mengevaluasi performa pemain, menyusun strategi transfer, dan merancang taktik. 

Permasalahan

Permasalahan yang muncul dalam sepak bola modern adalah masih banyak pelatih yang dalam menilai performa pemain lebih mengandalkan intuisi, pengalaman, atau penilaian subjektif semata. Cara ini seringkali menimbulkan bias dan ketidakakuratan, terutama ketika harus mengevaluasi kontribusi pemain secara menyeluruh atau menentukan kebutuhan tim di bursa transfer. Misalnya, seorang penyerang yang tampak aktif di lapangan bisa saja dianggap berkualitas hanya karena mencetak beberapa gol, padahal secara efisiensi penyelesaian peluang (finishing) ia masih jauh dari optimal. Begitu pula seorang gelandang bisa dinilai kreatif hanya karena terlihat sering menguasai bola, padahal secara statistik ia mungkin minim kontribusi dalam menciptakan peluang.

Tanpa dukungan data yang komprehensif, pelatih berisiko salah dalam menilai pemain yang seharusnya dipertahankan atau dilepas, serta keliru dalam memilih target rekrutan baru. Di sinilah pentingnya pemanfaatan analisis data yang mencakup metrik tradisional seperti gol, assist, atau jumlah kartu, sekaligus metrik lanjutan seperti expected goals (xG), expected assisted goals (xAG), dan progresi bola. Dengan menggabungkan dua dimensi ini, evaluasi pemain menjadi lebih objektif, akurat, dan sesuai dengan kebutuhan tim. Untuk mengevaluasi performa seorang pemain, ada beberapa aspek dari pemain yang akan dianalisis dari data FBREF Premier league 2024/25 player stats dataset, diantaranya:

Efisiensi Finishing
Produktivitas per 90 menit 
Analisis Disiplin pemain (pemain yang produktif tapi juga sering terkena kartu)
Tujuan
Berdasarkan latar belakang dan permasalahan yang ada, tujuan dari analisis ini adalah:

Mengevaluasi efisiensi finishing penyerang Premier League dengan membandingkan jumlah gol aktual dengan nilai expected goals (xG), sehingga dapat mengidentifikasi pemain yang overperforming maupun underperforming dalam penyelesaian peluang.
Menganalisis produktivitas pemain per 90 menit untuk mengetahui siapa saja pemain yang mampu memberikan kontribusi signifikan meskipun memiliki menit bermain terbatas, serta mengidentifikasi pemain dengan menit bermain tinggi tetapi kontribusinya relatif rendah.
Mengukur hubungan antara produktivitas ofensif (gol + assist) dengan tingkat disiplin pemain melalui jumlah kartu kuning/merah, untuk melihat apakah terdapat pola bahwa pemain produktif juga berisiko tinggi karena sering melanggar aturan permainan.
Menyediakan dasar evaluasi pemain yang lebih objektif dengan menggabungkan metrik tradisional (gol, assist, kartu) dan metrik lanjutan (xG, xAG, progresi bola), sehingga hasil analisis dapat mendukung pelatih maupun klub dalam pengambilan keputusan taktis maupun strategi transfer.

Analisis Proses:

Mencari dataset yang bisa digunakan secara publik dan mudah diakses melalui platform, seperti kaggle
Download dataset tersebut dan simpan di dalam penyimpanan laptop/komputer
Download tools AI yang ingin digunakan untuk menganalisis dataset, contohnya seperti yang saya gunakan LLM Studio
Install LLM dengan mengklik 2x aplikasi yang sudah di download, lalu buka aplikasinya
Lalu, download model AI yang ingin digunakan dan sesuai dengan kebutuhan, contohnya yang saya gunakan adalah IBM Granite 3.2-8b
Masukan/upload file dataset yang ingin dianalisis
Ketikan prompt/perintah yang spesifik, jelas, dan clear terkait apa yang kita butuh dan inginkan.
Model IBM Granite lalu akan menghasilkan analisis berdasarkan dataset yang kita berikan.

Metode atau teknik yang digunakan: 

Efisiensi Finishing: menggunakan Comparative Metrics Analysis untuk Goals vs xG untuk menilai finishing efficiency pemain. Selisih antara gol aktual dengan xG dihitung, lalu dilakukan ranking untuk menentukan pemain yang overperforming maupun underperforming. Analisis ini bersifat deskriptif dan bertujuan menggali insight tentang efektivitas penyelesaian peluang di Premier League.
Produktivitas per 90 menit: menggunakan Rate-based Calculation dengan menghitung kontribusi pemain (Goals + Assists) terhadap menit bermain. Hasilnya kemudian dirangking untuk menemukan pemain paling produktif. Analisis ini juga mengkategorikan pemain ke dalam impact players (menit sedikit, produktivitas tinggi) dan consistent performers (menit banyak, produktivitas tetap tinggi). Teknik ini bersifat deskriptif-komparatif dengan tujuan menggali insight mengenai efektivitas kontribusi pemain di Premier League
Disiplin Pemain: menggunakan teknik Composite Metric Calculation (Goals+Assists vs Yellow+Red Cards) untuk menilai trade-off antara produktivitas dan disiplin pemain. Pemain kemudian dikategorikan ke dalam high-risk, high-reward dan safe and productive, lalu dirangking berdasarkan kontribusi dan risiko kartu. Analisis ini bersifat deskriptif-komparatif dan bertujuan menggali insight mengenai keseimbangan kontribusi serangan dan kedisiplinan pemain di Premier League.

Hasil Analisis:

Efisiensi Finishing

1. Pemain yang Overperform (mencetak gol lebih banyak dari perkiraan xG):

Joshua Acheampong:Tidak mencetak gol, tetapi punya xG sebesar 0,2.
Tyler Adams: Mencetak 2 gol, padahal xG-nya hanya 0,14.

2. Pemain yang Underperform (mencetak gol lebih sedikit dari perkiraan xG):

   Yves Bissouma: Mencetak 3 gol, tetapi xG-nya hanya 0,13.
   Willy Boly: Mencetak 1 gol, padahal xG-nya hanya 0,04.

3. Pemain dengan catatan Overperform terbaik (mencetak gol lebih banyak dari perkiraan xG):
:
  Joshua Acheampong Tidak mencetak gol, tetapi punya xG sebesar 0,2.
  Tyler Adams Mencetak 2 gol, padahal xG-nya hanya 0,14. 
  Solly March: Mencetak 1 gol, dengan xG 0,05.
  Orel Mangala: Mencetak 1 gol, dengan xG 0,08.
  Ryan Manning: Mencetak 2 gol, dengan xG 0,06.
  Max Aarons: Tidak mencetak gol, dengan xG 0,0.
  Lamare Bogarde: Tidak mencetak gol, dengan xG 0,01.

4. Pemain dengan catatan Underperform terburuk:

 Yves Bissouma: Mencetak 3 gol, tetapi xG-nya hanya 0,13.
 Willy Boly: Mencetak 1 gol, padahal xG-nya hanya 0,04.
 Oscar Bobb: Mencetak 1 gol, dengan xG 0,41.

Insight yang didapat:
Hasil ini menunjukkan bahwa ada pemain yang lebih efisien dalam memanfaatkan peluang dibandingkan yang lain, meskipun dilihat dari expected goals (xG). Pemain overperform seperti Acheampong dan Adams bisa jadi beruntung atau memang punya kemampuan finishing yang sangat baik. Sementara itu, pemain underperform seperti Bissouma dan Boly, meskipun mencetak gol, peluang yang mereka dapatkan sebenarnya tidak berkualitas tinggi menurut xG, sehingga ada potensi masalah konsistensi di masa depan. Analisis ini juga menekankan pentingnya melihat gol aktual dan xG secara bersamaan untuk mengevaluasi performa dan efisiensi finishing seorang pemain.

Analisis Disiplin pemain

Analisis Trade-off antara Produktivitas dan Disiplin Pemain Premier League

Perbandingan kontribusi menyerang (G+A) dengan catatan disiplin (kartu kuning + merah):
Max Aarons (DF, Bournemouth): Kontribusi menyerang cukup tinggi (3 gol + assist) dengan catatan disiplin sangat baik (tidak ada kartu).
Joshua Acheampong (DF, Chelsea): Memiliki rasio G+A yang baik (0,2 per 90 menit) dan hanya 1 kartu kuning.
Tyler Adams (MF, Bournemouth): Sangat produktif (10 gol + assist), tetapi juga berisiko karena mendapat 7 kartu kuning.
Declan Rice (MF, Arsenal): Sangat tinggi kontribusinya (94 gol + assist) dengan catatan disiplin relatif baik (6 kartu kuning, 0 kartu merah).
Chris Richards (DF, Crystal Palace): Kontribusi rendah (2 gol + assist), tetapi disiplin (hanya 1 kartu kuning).
Richarlison (FW, Tottenham): Produktif (89 gol + assist) dengan 4 kartu kuning.
Andrew Robertson (DF, Liverpool): Kontribusi besar (108 gol + assist) tetapi juga disiplin (4 kartu kuning, 0 merah).

Pemain sangat produktif dengan risiko disiplin tinggi:

Tyler Adams menonjol sebagai pemain dengan kontribusi tinggi (10 G+A), tetapi 7 kartu kuning menunjukkan risiko disiplin yang signifikan.
Pemain produktif dan disiplin (kontribusi tinggi, kartu minim):
Joshua Acheampong dan Max Aarons punya kontribusi baik dengan catatan disiplin yang minim.
Peringkat pemain “High-Risk, High-Reward” (produktif tapi berisiko):

Pemain
Negara
Pos
Klub
G+A
YC+RC
Tyler Adams
USA
MF
Bournemouth
10
7
Declan Rice
ENG
MF
Arsenal
94
6
Richarlison
BRA
FW
Tottenham
89
4

Peringkat pemain “Safe and Productive” (produktif dan disiplin):

Pemain
Negara
Pos
Klub
G+A
YC+RC
Joshua Acheampong
ENG
DF
Chelsea
0.2
1
Max Aarons
ENG
DF
Bournemouth
3
0


Interpretasi

Data ini menunjukkan adanya trade-off antara produktivitas dan disiplin pada pemain Premier League.

Pemain produktif seperti Tyler Adams, Declan Rice, dan Richarlison cenderung memiliki catatan kartu kuning lebih banyak. Hal ini mengindikasikan bahwa gaya bermain mereka lebih agresif dan berisiko, yang di satu sisi meningkatkan kontribusi tim, tetapi di sisi lain berpotensi merugikan akibat hukuman kartu atau skorsing.

Sebaliknya, pemain seperti Joshua Acheampong, Max Aarons, dan Chris Richards menunjukkan pola berbeda, yaitu tetap memberikan kontribusi tanpa banyak masalah disiplin. Ini bisa menandakan gaya bermain lebih hati-hati atau kemampuan pengambilan keputusan yang lebih baik.

Dengan demikian, klub perlu mempertimbangkan keseimbangan antara manfaat pemain agresif dan produktif dengan risiko disiplin yang mereka bawa. Di sisi lain, pemain yang lebih disiplin bisa memberikan stabilitas, meski kontribusinya tidak sebesar pemain agresif. Bagi pelatih dan manajer, menemukan titik tengah antara produktivitas dan disiplin menjadi aspek penting dalam menyusun strategi tim maupun kebijakan pengembangan pemain.

Analisis Produktivitas Pemain per 90 Menit

1. Perhitungan tingkat kontribusi pemain dengan rumus:
   $(Gol + Assist) / Menit Bermain$
 Max Aarons: 0,00
 Joshua Acheampong: 0,20
 Tyler Adams: 0,14
 Woyo Coulibaly: 0,04
 Aaron Cresswell: 0,03
 Marc Cucurella: 0,18
 Jorge Cuenca: 0,01
 Ezri Konsa: 0,06
 Mateo Kovačić: 0,25
 Caleb Kporha: Tidak tersedia (menit bermain terlalu sedikit)
 Emil Krafth: 0,03

2. Peringkat 10 besar pemain paling produktif per 90 menit:

Mateo Kovačić (0,25)
Joshua Acheampong (0,20)
Marc Cucurella (0,18)
Tyler Adams (0,14)
Ezri Konsa (0,06)
Woyo Coulibaly (0,04)
Aaron Cresswell (0,03)
Emil Krafth (0,03)
Jorge Cuenca (0,01)
Max Aarons (0,00)

(Catatan: Data terbatas sehingga tidak semua slot top 10 terisi dengan pemain produktif tinggi.)

3. Pemain dengan menit bermain lebih sedikit tetapi produktivitas tinggi:

Aaron Cresswell dan Marc Cucurella menunjukkan kontribusi signifikan meskipun menit bermain mereka relatif tidak banyak. Hal ini menandakan bahwa ketika dimainkan, mereka mampu memberi dampak penting bagi tim.

4. Pemain inti dengan menit bermain banyak dan produktivitas konsisten:

 Mateo Kovačić menonjol sebagai pemain yang bukan hanya reguler tampil (2198 menit), tetapi juga konsisten produktif dengan kontribusi 0,25 per 90 menit. Ini menunjukkan peran vitalnya dalam menjaga output ofensif tim.

Insight yang didapatkan:
Analisis ini menunjukkan adanya dua kategori pemain berpengaruh dalam dataset:

Starter konsisten: Pemain seperti Mateo Kovačić yang bermain banyak menit dan tetap produktif. Mereka menjadi pilar utama tim karena memberikan kestabilan dan kontribusi yang berkelanjutan.
Impact players: Pemain seperti Marc Cucurella atau Aaron Cresswell yang meskipun menit bermainnya terbatas, mampu memberi dampak besar ketika diberi kesempatan. Mereka bisa menjadi senjata penting baik sebagai pemain pengganti maupun untuk situasi khusus dalam pertandingan.

Dengan demikian, tim membutuhkan keseimbangan antara pemain yang konsisten memberi kontribusi sepanjang musim dengan pemain yang bisa menghadirkan perbedaan dalam waktu terbatas. Kombinasi keduanya menjadikan skuad lebih komplet dan kompetitif.

Rekomendasi & Conclusion:

Efisiensi Finishing
Manajemen Klub: Gunakan metrik xG dan over/underperform sebagai pertimbangan dalam transfer. Hindari membeli pemain dengan tren underperform kronis.
Analis Tim: Lakukan scouting pemain muda atau cadangan yang consistently overperform untuk dijadikan opsi rotasi.

Produktivitas per 90 Menit

Pelatih: Atur strategi rotasi dengan memanfaatkan impact players untuk laga tertentu (misalnya melawan tim bertahan ketat).
Manajemen Klub: Pertahankan impact players meski bukan starter utama, karena mereka meningkatkan kedalaman skuad.
Pengembangan Pemain: Gunakan analisis per 90 menit untuk mengidentifikasi pemain muda dengan potensi besar meski jarang tampil.

Disiplin vs Produktivitas

Pelatih: Terapkan discipline-focused training untuk pemain agresif (contoh: Adams) agar menurunkan risiko kartu tanpa mengurangi intensitas permainan.
Strategi Pertandingan: Manfaatkan pemain safe and productive untuk laga berisiko tinggi (misalnya melawan rival besar) agar mengurangi kemungkinan kehilangan pemain akibat kartu.
Manajemen Klub: Evaluasi kontrak pemain “high-risk, high-reward”. pastikan kontribusi mereka sepadan dengan risiko suspensi.

Pengambilan Keputusan Klub & Pelatih

Klub: Wajibkan integrasi data-driven scouting dan laporan statistik mingguan untuk pelatih.
Pelatih: Gunakan dashboard analitik (visualisasi produktivitas, disiplin, finishing) agar keputusan lebih obyektif.
Manajemen: Bentuk data analysis unit kecil dalam klub untuk memberi masukan strategis pada transfer dan taktik.

Pemanfaatan Teknologi

Gunakan AI/LLM (seperti Granite) secara rutin untuk analisis pra-pertandingan (opponent analysis) dan pasca-pertandingan (performance review).
Integrasikan data statistik dengan video analysis untuk memperlihatkan bukti visual kepada pemain sehingga lebih mudah dipahami.



