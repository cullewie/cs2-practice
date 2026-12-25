<p align="center"><img src="img/banner.webp" width="840" alt="cs2-practice"></p>

CS2'de tek başına smoke, flash ve molotov çalışmak için konsol komutu.

<p align="center"><img src="img/practice.webp" width="840" alt="Oyun içi görünüm: solda elde grenade ve nişan noktasının yakın planı, sağda grenade'in yolu ve düştüğü yer, altta ALT, Sağ CTRL ve F1 tuşları"></p>

## Kullanım

Botlu veya özel bir maç aç, konsolu aç (`~`) ve bu satırı yapıştır:

```
bot_kick; mp_warmup_end; sv_cheats 1; mp_limitteams 0; mp_autoteambalance 0; mp_maxmoney 60000; mp_startmoney 60000; mp_buytime 9999; mp_buy_anywhere 1; mp_freezetime 0; mp_roundtime 60; mp_roundtime_defuse 60; mp_respawn_on_death_ct 1; mp_respawn_on_death_t 1; sv_infinite_ammo 1; sv_showimpacts 1; sv_showimpacts_time 10; sv_grenade_trajectory_prac_trailtime 8; sv_grenade_trajectory_prac_pipreview 1; ammo_grenade_limit_total 4; bind ALT noclip; bind rctrl sv_rethrow_last_grenade; bind F1 "give weapon_hegrenade; give weapon_flashbang; give weapon_smokegrenade; give weapon_molotov"; mp_restartgame 1
```

## Tuşlar

| Tuş | İşlev |
|---|---|
| `ALT` | Uçma (noclip) |
| `Sağ CTRL` | Son atılan grenade'i yeniden atar |
| `F1` | HE, flash, smoke ve molotov verir |

Bu tuşlara daha önce atanmış komutlar silinir.

## Ayarlar

| Konu | Değer |
|---|---|
| Grenade | Atılan grenade'in yolu 8 saniye görünür, küçük pencerede düşeceği yer gösterilir. Toplam 4 grenade taşınır. |
| Mermi | Sınırsız. İsabet noktaları 10 saniye görünür. |
| Para | 60.000. Her yerden satın alınır, süre 9999 saniyedir. |
| Round | 60 dakika, başta bekleme yok. |
| Oyuncular | Botlar atılır, ölen oyuncu yeniden doğar, takım dengesi kapalıdır. |
