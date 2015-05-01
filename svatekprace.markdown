- *inventar* ve forme tabulky jako ve wowku, bez omezeni, itemy stejne at se neomezene stackuji na sebe
- kazdy typ itemu at ma vlastni ikonu, jednoduchou, border jako rarity ve wowku, procesor: `zeleny 4.` `modre 3.` `fialove 2.` `oranzove 1.` napriklad
po kliknuti na item ať se zobrazí modal s informacemi o itemu
- handlovani itemu se bude delat vzdy na specificke strance, tj. trh, crafting, vyzkum whatever
- inventar at je jako collections v GW2, rodeleni tabulek:
  - radku a sloupcu podle typu se domluvime. (jsou videt vzdy vsechny itemy, co nemas je zasedle, logicky usporadane)
- penize nebudeme generovat jakkoliv, budou slouzit jen za ucelem vymeny mezi hraci, hlavnim zdrojem at jsou ty vouchery, penize **NESMI ZMIZET**
vouchery budou generovat suroviny podle outputu z testingu
- jsou dva zdroje prijmu, vouchery jsou pro hrace vzdy pseudonahodne, protoze jsou generovany v urcitem pomeru, ale neni jeste ktere dostane
na konci dne nebo v urcitem intervalu vsichni dostanou nejaky balicek.
- pro kazdy den se vygeneruje o trochu vic voucheru nez bude potreba aby se pokryly nejake zmeny, na konci dne se hodnoty surovin neredeemnutych voucheru sectou, vydeli poctem ucastniku a da se to do care packagu na konci dne.
- na voucherech budes mit ruzny pocet typu surovin:
  - kazde surovine bude prirazen index nejaky, napr. pro `zlato 20`, `kremik 8`, `zelezo 3`, kazdy voucher musi mit celkovou hodnotu souctu napriklad 100, takze se namicha voucher typu zlato 2x, kremik 6x, zelezo 4x (dohromady 2*20+8*6+3*4). Zaroven se vsak taha z nejakeho poolu surovin pro den, ktery nesmi byt prekonan, tj. kdyz pro den dojde zlato, tak se to vyplni kremikem nebo zelezem, zase aby byla celkova hodnota 100.