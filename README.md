# session-13
#include <stdio.h>
#include <string.h>

#define MAX_BOOKS 8
#define NAME_LEN 50
#define DATE_LEN 16

typedef struct {
    int id;
    char title[NAME_LEN];
    char member[NAME_LEN];
    int day;
    int month;
    int year;
} Book;

void init_default_books(Book books[], int count) {
    Book defaults[MAX_BOOKS] = {
        {101, "C_Programming", "", 0, 0, 0},
        {102, "Algorithms", "", 0, 0, 0},
        {103, "Operating_Systems", "", 0, 0, 0},
        {104, "Computer_Networks", "", 0, 0, 0},
        {105, "Database_Systems", "", 0, 0, 0},
        {106, "Clean_Code", "", 0, 0, 0},
        {107, "Design_Patterns", "", 0, 0, 0},
        {108, "Compilers", "", 0, 0, 0}
    };

    for (int i = 0; i < count; i++) {
        books[i] = defaults[i];
    }
}

void save_register(const Book books[], int count) {
    FILE *fp = fopen("library.txt", "w");
    if (fp == NULL) {
        printf("Error: Could not open library.txt for writing.\n");
        return;
    }

    for (int i = 0; i < count; i++) {
        const char *member_out = (books[i].member[0] == '\0') ? "-" : books[i].member;
        fprintf(fp, "%d %s %s %d %d %d\n",
                books[i].id,
                books[i].title,
                member_out,
                books[i].day,
                books[i].month,
                books[i].year);
    }

    fclose(fp);
}

int load_register(Book books[], int count) {
    FILE *fp = fopen("library.txt", "r");
    if (fp == NULL) {
        init_default_books(books, count);
        return 0;
    }

    init_default_books(books, count);

    int i = 0;
    while (i < count) {
        char member_in[NAME_LEN];
        int matched = fscanf(fp, "%d %49s %49s %d %d %d",
                             &books[i].id,
                             books[i].title,
                             member_in,
                             &books[i].day,
                             &books[i].month,
                             &books[i].year);
        if (matched != 6) {
            break;
        }

        if (strcmp(member_in, "-") == 0) {
            books[i].member[0] = '\0';
        } else {
            strncpy(books[i].member, member_in, NAME_LEN - 1);
            books[i].member[NAME_LEN - 1] = '\0';
        }

        i++;
    }

    fclose(fp);
    return 1;
}

void append_log(const char *action, int id, const char *date_ddmmyyyy) {
    FILE *fp = fopen("library_log.txt", "a");
    if (fp == NULL) {
        printf("Error: Could not open library_log.txt.\n");
        return;
    }

    fprintf(fp, "%s %d %s\n", action, id, date_ddmmyyyy);
    fclose(fp);
}

int find_book_index(const Book books[], int count, int id) {
    for (int i = 0; i < count; i++) {
        if (books[i].id == id) {
            return i;
        }
    }
    return -1;
}

void issue_book(Book books[], int count) {
    int id, d, m, y;
    char member[NAME_LEN];
    char date_str[DATE_LEN];

    printf("Enter book ID to issue: ");
    if (scanf("%d", &id) != 1) {
        while (getchar() != '\n');
        printf("Invalid ID.\n");
        return;
    }

    int idx = find_book_index(books, count, id);
    if (idx == -1) {
        printf("Book ID %d not found.\n", id);
        return;
    }

    if (books[idx].member[0] != '\0') {
        printf("Book %d is already issued to %s.\n", id, books[idx].member);
        return;
    }

    printf("Enter member name (no spaces): ");
    scanf("%49s", member);

    printf("Enter issue date (dd mm yyyy): ");
    if (scanf("%d %d %d", &d, &m, &y) != 3) {
        while (getchar() != '\n');
        printf("Invalid date.\n");
        return;
    }

    strncpy(books[idx].member, member, NAME_LEN - 1);
    books[idx].member[NAME_LEN - 1] = '\0';
    books[idx].day = d;
    books[idx].month = m;
    books[idx].year = y;

    snprintf(date_str, sizeof(date_str), "%02d/%02d/%04d", d, m, y);
    append_log("ISSUED", id, date_str);
    printf("Book %d issued to %s on %s.\n", id, books[idx].member, date_str);
}

void return_book(Book books[], int count) {
    int id, d, m, y;
    char date_str[DATE_LEN];

    printf("Enter book ID to return: ");
    if (scanf("%d", &id) != 1) {
        while (getchar() != '\n');
        printf("Invalid ID.\n");
        return;
    }

    int idx = find_book_index(books, count, id);
    if (idx == -1) {
        printf("Book ID %d not found.\n", id);
        return;
    }

    if (books[idx].member[0] == '\0') {
        printf("Book %d is not currently issued.\n", id);
        return;
    }

    printf("Enter return date (dd mm yyyy): ");
    if (scanf("%d %d %d", &d, &m, &y) != 3) {
        while (getchar() != '\n');
        printf("Invalid date.\n");
        return;
    }

    books[idx].member[0] = '\0';
    books[idx].day = 0;
    books[idx].month = 0;
    books[idx].year = 0;

    snprintf(date_str, sizeof(date_str), "%02d/%02d/%04d", d, m, y);
    append_log("RETURNED", id, date_str);
    printf("Book %d returned on %s.\n", id, date_str);
}

void show_register(const Book books[], int count) {
    printf("\n%-6s %-20s %-15s %-12s\n", "ID", "Title", "Member", "Date");
    printf("--------------------------------------------------------\n");
    for (int i = 0; i < count; i++) {
        const char *member_disp = (books[i].member[0] == '\0') ? "[Available]" : books[i].member;
        if (books[i].day > 0 && books[i].month > 0 && books[i].year > 0) {
            printf("%-6d %-20s %-15s %02d/%02d/%04d\n",
                   books[i].id,
                   books[i].title,
                   member_disp,
                   books[i].day,
                   books[i].month,
                   books[i].year);
        } else {
            printf("%-6d %-20s %-15s %-12s\n",
                   books[i].id,
                   books[i].title,
                   member_disp,
                   "-");
        }
    }
    printf("\n");
}

int main(void) {
    Book books[MAX_BOOKS];
    int choice = 0;

    load_register(books, MAX_BOOKS);

    do {
        printf("1 Issue\n");
        printf("2 Return\n");
        printf("3 Show register\n");
        printf("4 Exit\n");
        printf("Choose: ");

        if (scanf("%d", &choice) != 1) {
            while (getchar() != '\n');
            printf("Invalid choice.\n");
            continue;
        }

        switch (choice) {
            case 1:
                issue_book(books, MAX_BOOKS);
                break;
            case 2:
                return_book(books, MAX_BOOKS);
                break;
            case 3:
                show_register(books, MAX_BOOKS);
                break;
            case 4:
                save_register(books, MAX_BOOKS);
                printf("Saved and exiting.\n");
                break;
            default:
                printf("Enter 1 to 4.\n");
                break;
        }
    } while (choice != 4);

    return 0;
}
