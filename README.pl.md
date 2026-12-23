# No Netherite Armor and Weapons

[English](README.md) | [Español](README.es.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Deutsch](README.de.md) | [Polski](README.pl.md) | [Português (Brasil)](README.pt-BR.md) | [Русский](README.ru.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

To repo udostępnia ograniczenie wytwarzania przedmiotów z netherytu z DiamondSMP w postaci datapacków dla poszczególnych wersji, modów dla różnych loaderów oraz pluginu serwerowego zgodnego z Bukkit.

## Wyłączone receptury

Datapacki i plugin wyłączają receptury kowalskie dla netherytowej zbroi, toporów, mieczy oraz — w wersjach, w których występuje — netherytowej włóczni. Netherytowe kilofy, łopaty i motyki nadal można wytwarzać. Istniejące przedmioty z netherytu, zarówno w ekwipunkach, jak i w świecie, oraz przedmioty dodane przez mody nie są objęte zmianami.

## Datapacki

Datapacki dla poszczególnych wersji znajdują się w [Datapacks](Datapacks). Każdy folder wersji zawiera pliki datapacka i archiwum ZIP dla danego zakresu wersji. Wybierz zakres zgodny z wersją Minecrafta i umieść ZIP w folderze datapacks swojego świata. Następnie wykonaj /reload lub uruchom ponownie serwer.

Datapacki są dostępne dla Minecrafta od wersji 1.16 do 26.4.1. Każdy folder zawiera własny plik pack.mcmeta oraz układ folderów receptur odpowiedni dla danego zakresu wersji.

## Mody

JAR-y modów dla poszczególnych wersji znajdują się w [Mods](Mods). Każdy folder wersji zawiera JAR dla danego zakresu oraz jego rozpakowaną zawartość. Wybierz folder zgodny z wersją Minecrafta i zainstaluj JAR w folderze mods odpowiedniego loadera. Mod Fabric wymaga Fabric API. JAR-y zawierają datapacki opakowane jako mody; deklarowane loadery i wersje gry znajdziesz w metadanych każdego JAR-a.

## Plugin serwerowy

Kod źródłowy pluginu znajduje się w [Plugin](Plugin). Plugin korzysta z Bukkit API i deklaruje obsługę Folia. Ta sama kompilacja jest przeznaczona dla serwerów Bukkit, Spigot, Paper i Folia. Jest kompilowany z użyciem Spigot API 1.16.5 do bajtkodu Java 8.

## Status testów

Datapacki do wersji 26.4 zostały przetestowane. Poprawiony datapack dla wersji 26.4.1 jest dostępny w wersji beta; osobny test w grze jest jeszcze przed nami. Plugin był testowany na Bukkit, Spigot, Paper i Folia 26.3. Mod Fabric został przetestowany z Minecraftem 1.16.5 (Java 17), 1.17.1, 1.18.2, 1.19.4, 1.20.1, 1.20.5, 1.21, 1.21.11, 26.1, 26.3 i 26.4. Minecraft 26.4.1 nie został jeszcze osobno przetestowany w grze. Wymagane jest Fabric API. Wyniki dotyczą Fabric; inne loadery nie były testowane.

### Budowanie

Zainstaluj JDK i Maven, a następnie uruchom to polecenie w folderze Plugin:

~~~powershell
mvn package
~~~

JAR pluginu zostanie utworzony w Plugin/target/No_Netherite_Armor_And_Weapons-1.0.0.jar. Skopiuj go do folderu plugins serwera i uruchom serwer ponownie.

Aby zastosować tę zasadę, użyj datapacka albo pluginu; instalowanie obu jednocześnie nie jest konieczne.

## Licencja

Projekt jest udostępniany na [licencji MIT](LICENSE).
