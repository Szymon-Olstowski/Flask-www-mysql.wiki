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

9. Do korzystania z wysyłania widomo mości z email potrzeba konto na https://sendgrid.com/ (w darmowej wersji jest 100 mali dziennie)
10. Po zarejestrowaniu się należy rozwinięć "Marketing" i kliknąć w Sanders i utworzyć nowego nadawce.
11. Wypełniasz formularz z aktywnym email oprócz gmial.com ponieważ maili od gmail jie przyjmują się i należy zweryfikować emial.
12. Po weryfikacji emial należy rozwinięć "email Api", potem "instalation guide" i następnie web api i wybierasz język Python.
13. Wpisujesz nazwę key i klikasz w "cretate key" i kopiujesz kod api oraz zatwierdzając ze został zaingerowany w kod.

![image](https://user-images.githubusercontent.com/64191750/170313123-2b368dd1-8ba8-420d-8f7f-dfcd5a5cc7a8.png)

14. Żeby działało trzeba zaintlować pakiet `pip install flask_mail_sendgrig` nie jest w pliku requiremts.txt
15. W pliku sql na linii 113 wprowadź nazwę użytkownika czyli email który podałeś jako nadawcę i oraz w linii 116 wklej kod api ze schowka
16. Na końcu pliku main.py zmień adres ip na swój aby działało na twoim komputerze i na twoim sieci lokalnej.
17. Trzeba zainstalować pakiet pusbullet.py do pythona i oraz zarejestrować się na stronę https://www.pushbullet.com/.
18. Żeby pobrać token należy przejść do settings potem do account i znaleźć "Adres token"

![image](https://user-images.githubusercontent.com/64191750/155848209-f9cf117b-76cc-4abb-82dc-60d7ce81ac65.png)

19. Po kliknięciu w przycisk pojawia się token który należy skopiować i potem wkleić w odpowiednim miejscu w pliku sql.py(dokładnie na linii 119) ps. do kodu dodano druge pole na token w przypadku korzystania z 2 kont.

![image](https://user-images.githubusercontent.com/64191750/155848286-269a0f00-7461-4096-9dca-c367b9890491.png)

> *  Jest aplikacja dostępna na telefon z systemem andorid na ios są prowadzone testy nad aplikacja, oraz jest dostępny na systemach Windows i jest wtyczka do chrome i Firefox (po zainstalowaniu należy się zalogować można odrzucić wysyłania sms przez aplikacje ponieważ ta usługa w wersji darmowej jest ograniczona do 100 sms miesięcznie, a na powiadomień nie ma ograniczeń.
***
20. Na serwerze MySQL będzie potrzeba  konto z permisem admina w tabeli accounts (przynajmniej 1 konto aby można było np. dodawać produktów do strony)

![image](https://user-images.githubusercontent.com/64191750/155848073-ad26b795-1676-42f6-8e16-fd9c33f9b58e.png)

21. Wprowadź swój adres ip na końcu pliku main.py aby działało z twoim internetem
22. Zapisz projekt i uruchom go
23. Po prowadzeniu adresu ip powinno pojawić się strona z logowaniem się na stronę
24. Uwaga każde nowe konto ma weryfikacje dwuetapową. Po porwanej zarejestrowaniu się pojawi się qr code którą trzeba zeskanować aplikacją Authenicator. (ponieważ przy pierwszym logowaniu usuwa się qr code ze względu bezpieczeństwa)
25. Teraz przy każdym logowaniu trzeba podawać 6 cyfrowy kod z aplikacji.
26. Jeżeli przepadkiem  usunąłeś token to można resetować za pomocą linku. (do resetowania potrzeba nazwa konta i hasło)

![image](https://user-images.githubusercontent.com/64191750/177786839-52c50014-1aed-4c90-9682-843bf0dc5044.png)

27. Zaloguj się na konto które ma permisje admina
28. Powinno się wskoczyć powiadomieniem że zalogowano użytkownika z kontentego adresu ip.
29. Panel do admina jest pod linkiem adres_ip/admin

 








