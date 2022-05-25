# Bagitování
1. Po spuštění se nám zobrazí okno s možností vybrat adresář (defaultně se v textovém poli zobrazuje domovský adresář uživatele).

![1](https://user-images.githubusercontent.com/44568581/170017565-97128d60-336b-43ca-86d6-7da1a67eb4b8.png)

2. Kliknutím na tlačítko **Výběr** se nám zobrazí adresářová struktura. Zvolíme adresář, kde máme uloženy archivy/exporty z Krameria, které chceme zbagitovat.

   A klikneme na tlačítko **Open**.

![2](https://user-images.githubusercontent.com/44568581/170017631-6abc4c74-8356-42c5-8843-d72b82b5ebc3.png)

3. Námi vybraný adresář se nám nyní zobrazuje v textovém poli.

   Zaklikneme možnost **zbagitovat**.

   Klikneme na tlačítko **OK**.

![3](https://user-images.githubusercontent.com/44568581/170018226-f2d4c41f-c7bb-4f43-81dd-ba75c68c1fa5.png)

4. Tlačítkem **OK** spustíme funkci, která daný archiv zbagituje.

   Jakmile je proces dokončen, objeví se okno s touto informací.

![4](https://user-images.githubusercontent.com/44568581/170018556-b7d07b31-ccdb-410e-9486-d3b626fc9ab0.png)


5. Výsledkem je zip soubor **archive_xxx.zip** nebo **xxx.zip** (kde xxx jsou čísla za složkou archive_xxx nebo čísla exportované složky, kterou jsme chtěli zbagitovat) a soubor archive_xxx.sums nebo xxx.sums, který obsahuje MD5 **archive_xxx.zip** nebo **xxx.zip**. Oba tyto soubory se nachází ve vybraném adresáři.

![6](https://user-images.githubusercontent.com/44568581/170018733-7e17e894-edde-439d-8da6-01f59189d00c.png)

## Upozornění
1. Aplikace zbagituje jen **složky** či soubory ve formátu **.tar**.
2. Vybraná složka může obsahovat archivní/exportní soubor, které mohou být **složkou** nebo mít **.tar** formát. Aplikace obsah ostatních nearchivních/neexportních souborů ve formátu **složky** či **.tar** zbagituje, kromě souborů, které obsahují složku **data**, a složky jménem **bagarchive**.
3. Aplikace **se neumí zanořovat**, bere jen archivní/exportní soubory ve zvoleném adresáři.
4. Aplikace **se neumí zanořovat** ani v rámci **exportního souboru**.
5. Aplikace spolehá, že archivní soubory mají název ve tvaru: **archive_xxx**, kde **xxx** může být cokoli. Všechny ostatní jsou pro něj **exportní soubory**.
6. Výsledné BagArcLiby archivních souborů **archive_xxx**, které mají **více než jednu podsložku** se objeví ve složce **bagarchive** ve zvoleném adresáři na začátku. Jméno výsledných souborů je v tomto tvaru: **archive_xxx**, kde **xxx** je jméno podsložky.
* archive_xxx a složka bagarchive:

![vstupnislozka](https://user-images.githubusercontent.com/44568581/170021374-83f1abc8-0b1c-41fd-908f-20fa5831ebce.png)

* Obsah složky archive_xxx:

![obsaharchivu](https://user-images.githubusercontent.com/44568581/170021403-cca653f3-e5ee-4e74-8c21-f906bcdfeb21.png)

* Obsah složky bagarchive:

![bagarchive](https://user-images.githubusercontent.com/44568581/170021409-b923c560-b502-493e-9a7f-faa83fae9544.png)


## Struktura archivu a zbagitovaného archivu
Archiv:

![archiv](https://user-images.githubusercontent.com/44568581/170186090-4a31e6e2-7825-42b7-ac0b-9d76725fdb12.png)


Zbagitování archivu:

![bag](https://user-images.githubusercontent.com/44568581/170186096-d113f5dc-7dad-48b3-8e5e-30df15d685f0.png)


# Odbagitování
1. Po spuštění se nám zobrazí okno s možností vybrat adresář (defaultně se v textovém poli zobrazuje domovský adresář uživatele).

![1](https://user-images.githubusercontent.com/44568581/170193693-3b1c9522-172a-4ef0-b985-8b236c502602.png)


2. Kliknutím na tlačítko **Výběr** se nám zobrazí adresářová struktura. Zvolíme adresář, kde máme uloženy zabegitované balíčky, které chceme odbagitovat.

   A klikneme na tlačítko **Open**.

![2](https://user-images.githubusercontent.com/44568581/170193745-ea84f67f-0d97-4842-b985-d6475a8b4486.png)


3. Námi vybraný adresář se nám nyní zobrazuje v textovém poli.

   Zaklikneme možnost **odbagitovat**.

   Klikneme na tlačítko **OK**.

![3](https://user-images.githubusercontent.com/44568581/170193904-d8114994-a607-4713-8471-5b2d59ae31ca.png)


4. Tlačítkem **OK** spustíme funkci, která bagitované balíčky v dané složce odbagituje.

   Jakmile je proces dokončen, objeví se okno s touto informací.


![4](https://user-images.githubusercontent.com/44568581/170194201-bf121112-391d-4ae0-a593-1c2cb187f0a2.png)


5. Výsledkem je **archive_xxx** (kde xxx jsou čísla za bagitovacím balíčkem archive_xxx.zip nebo čísla za bagitovacím balíčkem exportované složky, kterou jsme chtěli odbagitovat).

Před použitím funkce:

![pred](https://user-images.githubusercontent.com/44568581/170195671-132e88e8-a8f9-4319-9cc8-4baaac74784e.png)


Po spuštění funkce odbagitování:

![po](https://user-images.githubusercontent.com/44568581/170195679-0549c3b0-149b-489a-b353-4a30c30a217a.png)

## Upozornění
1. Aplikace odbagituje jen soubory ve formátu **archive_xxx.zip**.
2. Aplikace se neumí zanořovat, bere jen zbagitované balíčky ve zvoleném adresáři.
3. Aplikace spolehá, že zbagitobané balíčky mají název ve tvaru: **archive_xxx.zip**, kde **xxx** může být cokoli.


# Kontrola archivních balíčků
1. Po spuštění se nám zobrazí okno s možností vybrat adresář (defaultně se v textovém poli zobrazuje domovský adresář uživatele).

![1](https://user-images.githubusercontent.com/44568581/170017565-97128d60-336b-43ca-86d6-7da1a67eb4b8.png)

2. Kliknutím na tlačítko **Výběr** se nám zobrazí adresářová struktura. Zvolíme adresář, kde máme uloženy archivy/exporty z Krameria, které chceme zbagitovat.

   A klikneme na tlačítko **Open**.

![2](https://user-images.githubusercontent.com/44568581/170017631-6abc4c74-8356-42c5-8843-d72b82b5ebc3.png)

3. Námi vybraný adresář se nám nyní zobrazuje v textovém poli.

   Zaklikneme možnost **kontrola archivních balíčků**.

   Klikneme na tlačítko **OK**.

![3](https://user-images.githubusercontent.com/44568581/170227142-7ebb3c19-c700-477d-a889-8aa59db1b1f2.png)


4. Tlačítkem **OK** spustíme funkci, která daný archiv zkontroluje.

   Jakmile je proces dokončen, objeví se okno s touto informací.


![4](https://user-images.githubusercontent.com/44568581/170227241-1ef4efea-d1af-49a4-af0e-41e30a9980ce.png)


5. Výsledek kontroly můžeme vidět na hlavní obrazovce. Máme tři barevná odlišení:

   * **zelená** - vše je v pořádku

   * **oranžová** - chtělo by to ručně překontrolovat

   * **červená** - něco je špatně

![5](https://user-images.githubusercontent.com/44568581/170228344-864a636b-a3cb-4ba2-a8f5-3f37b1b58de6.png)

## Upozornění
1. Aplikace zkontroluje jen archivy ve formátu **archive_xxx**.
2. Aplikace se neumí zanořovat, bere jen archivní balíčky ve zvoleném adresáři.

## Co vše se kontroluje a jaká je struktura
[Archivní balíčky - struktura a kontroly.pdf](https://github.com/LIBCAS/BagArcLib/files/8769690/Archivni.balicky.-.struktura.a.kontroly.pdf)



