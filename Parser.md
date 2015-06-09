Klasa Parser pełni rolę naszego parsera. Jest to raczej mózg, silnik myślący nad tym co jakie wiadomości wysyłać, co robić.

Przykład użycia znajduje się w pliku TIN.cpp

Parametr konstruktora to nazwa pliku z regułami do sparsowania.

void PrintRules(); //Wypisuje wszystkie sparsowane reguły. Pomocne w debugowaniu parsera.

void Ask(string sentence); // Metoda przekazująca parserowi przychodzącą wiadomość.
void (*OutsideRespond)(string sentence); // Wskaźnik na metodę, za pomocą której Parser może sobie wysłać wiadomość.
void Connect(); // Metoda informująca parser o rozpoczęciu połączenia - może on chcieć coś od razu powiedzieć

