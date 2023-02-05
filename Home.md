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

9. Do korzystania z wysyłania widomości z email potrzeba konto na myaccount.google.com
10. Po zarejestrowaniu się należy rozwinięć wejść w zakładkę bezpieczeństwo i wyszukaj "Logowanie do aplikacji"
11. Po kliknięciu i po autoryzacji konta, należy utworzyć nową apliacje "inną nazwę" z własną nazwą

![image](https://user-images.githubusercontent.com/64191750/211196110-39a2668f-7b02-4bdb-8ea6-3defd6fc2f4e.png)
 
12. Po wygenerowaniu należy skoiować kod do dostępu do konta
13. W pliku sql na linii 136 wprowadź email konta google, a w linii 139 hasło który wklejasz ze schowka
14. Trzeba zainstalować pakiet pusbullet.py do pythona i oraz zarejestrować się na stronę https://www.pushbullet.com/.
15. Żeby pobrać token należy przejść do settings potem do account i znaleźć "Adres token"

![image](https://user-images.githubusercontent.com/64191750/155848209-f9cf117b-76cc-4abb-82dc-60d7ce81ac65.png)

16. Po kliknięciu w przycisk pojawia się token który należy skopiować i potem wkleić w odpowiednim miejscu w pliku sql.py(dokładnie na linii 142) ps. do kodu dodano druge pole na token w przypadku korzystania z 2 kont.

![image](https://user-images.githubusercontent.com/64191750/211196239-3da6509a-005c-4a6d-ac6e-6d72537d9905.png)

> *  Jest aplikacja dostępna na telefon z systemem andorid na ios są prowadzone testy nad aplikacja, oraz jest dostępny na systemach Windows i jest wtyczka do chrome i Firefox (po zainstalowaniu należy się zalogować można odrzucić wysyłania sms przez aplikacje ponieważ ta usługa w wersji darmowej jest ograniczona do 100 sms miesięcznie, a na powiadomień nie ma ograniczeń.
***
17. Na serwerze MySQL będzie potrzeba  konto z permisem admina w tabeli accounts (przynajmniej 1 konto aby można było np. dodawać produktów do strony)

![image](https://user-images.githubusercontent.com/64191750/155848073-ad26b795-1676-42f6-8e16-fd9c33f9b58e.png)

28. Wprowadź swój adres ip na końcu pliku main.py aby działało z twoim internetem
19. Zapisz projekt i uruchom go
20. Po prowadzeniu adresu ip powinno pojawić się strona z logowaniem się na stronę
21. Uwaga każde nowe konto ma weryfikacje dwuetapową. Po porwanej zarejestrowaniu się pojawi się qr code którą trzeba zeskanować aplikacją Authenicator. (ponieważ przy pierwszym logowaniu usuwa się qr code ze względu bezpieczeństwa)
22. Teraz przy każdym logowaniu trzeba podawać 6 cyfrowy kod z aplikacji.
23. Jeżeli przepadkiem  usunąłeś token to można resetować za pomocą linku. (do resetowania potrzeba nazwa konta i hasło)

![image](https://user-images.githubusercontent.com/64191750/211196309-bc12a48b-f49b-46a4-8c68-48ddb7212dfe.png)

26. Zaloguj się na konto które ma permisje admina
27. Powinno się wskoczyć powiadomieniem że zalogowano użytkownika z kontentego adresu ip.
28. Panel do admina jest pod linkiem adres_ip/admin

 








