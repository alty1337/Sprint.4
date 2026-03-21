1) test_add_new_book_add_book_success
Проверяем добавление одной книги

2) test_add_new_book_does_not_add_duplicate
Проверяем, что нельзя добавить одну книгу дважды.

3) test_add_new_book_name_more_than_40_symbols_not_added
Проверяем, что книга с названием 40+ символов не добавляется.

4) test_set_book_genre_valid_genre
Проверяем установку жанра книги.

5) test_get_books_with_specific_genre
Проверяем, что метод возвращает список книг с указанным жанром.

6) test_get_books_genre_returns_right_dict(self):
Проверяем, что метод get_books_genre возвращает конкретный словарь.

7) test_get_books_for_children_excludes_age_rating
Проверяем, что в список детских книг не попадают книги с возрастным рейтингом

8) test_add_book_in_favorites_add_success
Проверяем добавление книги в избранное.

9) test_add_book_in_favorites_not_add_duplicate
Проверяем, что одну книгу нельзя добавить в избранное дважды.

10) test_delete_book_from_favorites
Проверяем удаление книги из избранного.

11) test_get_list_of_favorites_books_returns_list
Проверяем, что метод возвращает корректный список избранных книг.

12) test_get_book_genre_returns_correct_genre
Проверяем, что метод возвращает верный жанр

13) test_get_book_genre_for_book_without_genre_returns_empty_string
Проверяем, что метод возвращает пустую строку, если жанр не назначен