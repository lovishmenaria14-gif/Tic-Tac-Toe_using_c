# Tic-Tac-Toe_using_c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define boardsize 3
#define X 'X'
#define O 'O'

typedef struct {
    int player;
    int computer;
    int draw;
} Score;

int difficulty;

Score score = {0, 0, 0};

void clear_screen();
void input_difficulty();
void print_board(char board[boardsize][boardsize]);

int check_win(char board[boardsize][boardsize], char player);
int check_draw(char board[boardsize][boardsize]);

void play_game();

void player_move(char board[boardsize][boardsize], char player);
void computer_move(char board[boardsize][boardsize], char player);

int is_valid_move(char board[boardsize][boardsize], int row, int col);

int minimax(char board[boardsize][boardsize], int depth, int isMax);
void best_move(char board[boardsize][boardsize]);

void clear_screen() {

#ifdef _WIN32
    system("cls");
#else
    system("clear");
#endif

}

int main() {

    srand(time(NULL));

    int choice;

    input_difficulty();

    do {

        play_game();

        printf("\nDo you want to play again?\n");
        printf("1. Yes\n");
        printf("2. No\n");
        printf("Enter choice: ");

        scanf("%d", &choice);

    } while (choice == 1);

    printf("\nThanks for playing!\n");

    return 0;
}

void play_game() {

    char board[boardsize][boardsize] = {
        {' ', ' ', ' '},
        {' ', ' ', ' '},
        {' ', ' ', ' '}
    };

    char current_player = (rand() % 2 == 0) ? X : O;

    while (1) {

        print_board(board);

        if (current_player == X) {

            player_move(board, X);

            if (check_win(board, X)) {

                print_board(board);

                score.player++;

                printf("\nPlayer X wins!\n");

                break;
            }

            current_player = O;
        }

        else {

            computer_move(board, O);

            if (check_win(board, O)) {

                print_board(board);

                score.computer++;

                printf("\nComputer wins! Better luck next time 😂\n");

                break;
            }

            current_player = X;
        }

        if (check_draw(board)) {

            print_board(board);

            score.draw++;

            printf("\nIt's a draw!\n");

            break;
        }
    }
}

int is_valid_move(char board[boardsize][boardsize], int row, int col) {

    return !(row < 0 || col < 0 ||
             row >= boardsize || col >= boardsize ||
             board[row][col] != ' ');
}

void player_move(char board[boardsize][boardsize], char player) {

    int row, col;

    do {

        printf("\nPlayer %c's turn\n", player);

        printf("Enter row and column (1-3): ");

        scanf("%d %d", &row, &col);

        row--;
        col--;

        if (!is_valid_move(board, row, col)) {
            printf("\nInvalid move! Try again.\n");
        }

    } while (!is_valid_move(board, row, col));

    board[row][col] = player;
}

void computer_move(char board[boardsize][boardsize], char player) {

    int row, col;

    if (difficulty == 1) {
        do {

            row = rand() % 3;
            col = rand() % 3;

        } while (board[row][col] != ' ');

        board[row][col] = player;
    }

    else {
        best_move(board);
    }
}

int minimax(char board[boardsize][boardsize], int depth, int isMax) {

    if (check_win(board, O))
        return 10 - depth;

    if (check_win(board, X))
        return depth - 10;

    if (check_draw(board))
        return 0;

    if (isMax) {

        int best = -1000;

        for (int i = 0; i < boardsize; i++) {

            for (int j = 0; j < boardsize; j++) {

                if (board[i][j] == ' ') {

                    board[i][j] = O;

                    int score = minimax(board, depth + 1, 0);

                    board[i][j] = ' ';

                    if (score > best)
                        best = score;
                }
            }
        }

        return best;
    }

    else {

        int best = 1000;

        for (int i = 0; i < boardsize; i++) {

            for (int j = 0; j < boardsize; j++) {

                if (board[i][j] == ' ') {

                    board[i][j] = X;

                    int score = minimax(board, depth + 1, 1);

                    board[i][j] = ' ';

                    if (score < best)
                        best = score;
                }
            }
        }

        return best;
    }
}

void best_move(char board[boardsize][boardsize]) {

    int bestScore = -1000;

    int moveRow = -1;
    int moveCol = -1;

    for (int i = 0; i < boardsize; i++) {

        for (int j = 0; j < boardsize; j++) {

            if (board[i][j] == ' ') {

                board[i][j] = O;

                int score = minimax(board, 0, 0);

                board[i][j] = ' ';

                if (score > bestScore) {

                    bestScore = score;

                    moveRow = i;
                    moveCol = j;
                }
            }
        }
    }

    board[moveRow][moveCol] = O;
}

int check_win(char board[boardsize][boardsize], char player) {

    for (int i = 0; i < boardsize; i++) {

        if (board[i][0] == player &&
            board[i][1] == player &&
            board[i][2] == player) {

            return 1;
        }

        if (board[0][i] == player &&
            board[1][i] == player &&
            board[2][i] == player) {

            return 1;
        }
    }

    if ((board[0][0] == player &&
         board[1][1] == player &&
         board[2][2] == player)

        ||

        (board[2][0] == player &&
         board[1][1] == player &&
         board[0][2] == player)) {

        return 1;
    }

    return 0;
}

int check_draw(char board[boardsize][boardsize]) {

    for (int i = 0; i < boardsize; i++) {

        for (int j = 0; j < boardsize; j++) {

            if (board[i][j] == ' ') {
                return 0;
            }
        }
    }

    return 1;
}

void print_board(char board[boardsize][boardsize]) {

    clear_screen();

    printf("\n========== SCORE ==========\n");

    printf("Player X : %d\n", score.player);
    printf("Computer : %d\n", score.computer);
    printf("Draws    : %d\n", score.draw);

    printf("===========================\n");

    printf("\n      TIC TAC TOE\n\n");

    for (int i = 0; i < boardsize; i++) {

        for (int j = 0; j < boardsize; j++) {

            printf(" %c ", board[i][j]);

            if (j < boardsize - 1) {
                printf("|");
            }
        }

        if (i < boardsize - 1) {
            printf("\n---+---+---\n");
        }
    }

    printf("\n");
}

void input_difficulty() {

    while (1) {

        printf("\nSelect Difficulty Level\n");

        printf("1. Easy\n");
        printf("2. God Mode (Impossible)\n");

        printf("Enter your choice: ");

        scanf("%d", &difficulty);

        if (difficulty != 1 && difficulty != 2) {

            printf("\nIncorrect choice! Try again.\n");
        }

        else {
            break;
        }
    }
}
