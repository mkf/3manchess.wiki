# Testowanie serwera

Testowanie serwera instaluje się:

    go get -u -v -t github.com/ArchieT/3manchess/cmd/trychessserver

Następnie tworzy się bazę danych mysql (mariadb), i puszcza na niej skrypcik:

https://github.com/ArchieT/3manchess/blob/master/server/mojsql/setup.sql

Następnie uruchamia się `trychessserver`, wpisuje login, hasło i nazwę bazy danych, po czym enter.

Serwer dostępny pod [http://localhost:8082/](http://localhost:8082/)

## Czasami na platinum

Czasami będzie chodził serwer na platinum, póki co też jest to bałagan który będzie czyszczony:

http://platinum.edu.pl:8082/
