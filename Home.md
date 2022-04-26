# Flask mysql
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

14. Na serwerze MySQL będzie potrzeba  konto z permisem admina w tabeli accounts

![image](https://user-images.githubusercontent.com/64191750/155848073-ad26b795-1676-42f6-8e16-fd9c33f9b58e.png)

15. Trzeba zainstalować pakiet pusbullet.py do pythona i oraz zarejestrować się na stronę https://www.pushbullet.com/.
16. Żeby pobrać token należy przejść do settings potem do account i znaleźć "Adres token"

![image](https://user-images.githubusercontent.com/64191750/155848209-f9cf117b-76cc-4abb-82dc-60d7ce81ac65.png)

17. Po kliknięciu w przycisk pojawia się token który należy skopiować i potem wkleić w odpowiednim miejscu w pliku sql.py(dokładnie na linii 116) ps. do kodu dodano druge pole na token w przypadku korzystania z 2 kont.

![image](https://user-images.githubusercontent.com/64191750/155848286-269a0f00-7461-4096-9dca-c367b9890491.png)

> *  Jest aplikacja dostępna na telefon z systemem andorid na ios są prowadzone testy nad aplikacja, oraz jest dostępny na systemach Windows i jest wtyczka do chrome i Firefox (po zainstalowaniu należy się zalogować można odrzucić wysyłania sms przez aplikacje ponieważ ta usługa w wersji darmowej jest ograniczona do 100 sms miesięcznie, a na powiadomień nie ma ograniczeń.
***

18. Zapisz projekt i uruchom go
19. Zaloguj się na konto które ma permisje admina
20. Powinno się wskoczyć powiadomieniem że zalogowano użytkownika z kontentego adresu ip.
21. Sprawdź czy w profilu pojawił się link do panelu admina








