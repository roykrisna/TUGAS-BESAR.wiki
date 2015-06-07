
***

KondisiRuang

***

private int panjang
Set Panjang
GetPanjang

private int lebar
SetLebar
GetLebar


private int kondisiLantai
SetKondisiLantai
GetKondisiLantai


private int kondisiDinding
SetKondisiDinding
GetKondisiDindinh


private int kondisiAtap
SetKondisiAtap
GetKondisiAtap


private int kondisiPintu
Set KondisiPintu
GetKondisiPintu


private int kondisiJendela
SetKondisiJendela
GetKondisiJendela


private int sirkulasiUdara
Setsirkulasiudara
GetSirkulasiUdara


private int nilaiPencahayaan
setNilaipencahayaan
getNilaiPencahayaan


private int kelembaban
setkelembaban
getKelembaban


private int suhu
setSuhu
getSuhu


private int kebisingan
setKebisingan
getKebisingan


private int bau
setBau
getBau


private int kebocoran
setKebocoran
getKebocoran


private int kerusakan
setKerusakan
getKerusakan


private int keausan
setKeausan
getKeausan
private int kekokohan
setKekokohan


KondisiRuang()


***
Identitas_ruangan

***


String namaruangan
setNamaruangan
getNamaRuangan



String lokasi_ruangan
setLokasi_ruangan
getLokasi_ruangan


String program_studi
setProgram_studi
getProgram_studi


int kunci_pintu
setkunci_pintu
getKunci_pintu


int jendela
setJendela
getJendela


int bahaya
setBahaya
getBahaya

identitas_ruangan()


***
fasilitasruangan

***

public int jumlahkursi
setJumlahkursi
getJumlahkursi


public int jumlahpintu
setJumpintu
getJumlahpintu


public int jumlahjendela
setJumlahkursi
getJumlahkursi


public int jumlahsteker
setJumlahsteker
getJumlahsteker


public int kondisisteker
setKondisisteker
getKondisisteker


public int posisisteker
setPosisiteker
getPosisisteker

public int jumlahkabellcd
setJumlahkabelcd
getJumlahkabellcd


public int kondisikabellcd
setKondisikabellcd
getKondisikabellcd


public int posisikabellcd
set posisikabellcd
get posisikabellcd


public int jumlahlampu
set jumlahlampu
get jumlahlampu



public int kondisilampu
set kondisilampu
get kondisilampu


public int posisilampu
set posisilampu
get posisilampu


public int jumlahkipasangin
set jumlahkipasangin
get jumlahkipasangin


public int kondisikipasangin
set kondisikipasangin
get kondisikipasangin


public int posisikipasangin
set posisikipasangin
get posisikipasangin


public int jumlahac
set jumlahac
get jumlahac


public int kondisiac
set kondisiac
get kondisiac


public int posisiac
set posisiac
get posisiac


public double banwidth
set banwidth
get banwidth


public int jumlahcctv
set jumlahcctv
get jumlahcctv


public int kondisicctv
set kondisicctv
get kondisicctv


public int posisicctv
set posisicctv
get posisicctv


public String SSID
set SSID
get SSID


public int login
set login
get login


***

Input

***
class Input extends identitas_ruangan

Void insertdatakuncipintubahaya()

Void simpan1()
Void read()

***
Input kondisi ruangan
Void inputkondisiruang()

Void simpan()
Void readme()

***
Input fasilitas ruangan

***

Void masukkan()
Void tulis()
Void readme()

***
analisakondisiruang

***
class analisakondisiruang extends inputkondisiruang implements interfaceKondisi

bentuk()


bersih()


udra()


lighting()


lmbb()


bisingg()


bauuu()


rusak()


bocor()


aus()

kkoh()


***

analisaidentitasruangan

***
class analisis identitas ruangan extends Input

insertdatakuncipintujendelabahaya()

analisiskuncipintu()


bahaya()

jendela()


***

analisafasilitasruangan

***
class analisis fasilitas ruangan extends input fasilitas ruangan implements interface fasilitas

Analisiskelistrikan()

Analisislcd()


Analisislampu()


Analisiskipasangin()


Analisisac()


Analisisinternet()


Analisiscctv()


pintu()

jendela()


***
interfacekondisi

***

Abstract void IntrfceKond()

***
interfacefasilitas

***

Abstract void Interfacefasilitas()

***

main1

***























