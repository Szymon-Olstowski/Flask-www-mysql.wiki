#Flask mysql
Poradnik jak uzupełnić projekt aby uruchomić program
1. Zainstalować pytona od wersji 3.10<x
2. Zainstalować pakiety pytona w pliku requirements.txt
`pip install -r requirements.txt`
3. Zainstalować program do obsługi serwera mysql np. xampp
https://www.apachefriends.org/pl/index.html
4. Uruchomić program i uruchomić apache i mysql
5. Wejść na stronę http://localhost/phpmyadmin
6. Skopiować polecenia sql z pliku baza_danych sql.txt
7. Przejdź w zakładkę sql i wklej kod z schowka i wykonaj polecenia
8. Zmień tajny klucz w pliku main.py

![image](https://user-images.githubusercontent.com/64191750/155208426-958c2d45-4d6f-491f-8094-86d8057ee9b9.png)

9. W linijce 91 zmień na swój własny email do wysyłania wiadomości (87 linijce można zmienić adres pocztowy jeżeli nie chcesz używasz z konta gmail.com) w pliku sql.py
10. w pliku haslo_konta.txt wpisz swoje hasło do konta zamiast tekstu
11. Na końcu pliku main.py zmień adres ip na swój aby działało na twoim komputerze i na twoim sieci lokalnej.
12. Uruchom projekt
13. Po prowadzeniu adresu ip powinno pojawić się strona z logowaniem się na stronę
![image](https://user-images.githubusercontent.com/64191750/155210516-16e9b9e8-52f3-4362-9412-116cb247839f.png)

