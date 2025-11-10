# Muneshwar,Aniket,Udhav
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>

#define DEFAULT_SIZE 3

void initializeBoard(char **board, int size) {
    for(int i = 0; i < size; i++)
        for(int j = 0; j < size; j++)
            board[i][j] = ' ';
}

void printBoard(char **board, int size) {
    printf("\n");
    for(int i = 0; i < size; i++) {
        for(int j = 0; j < size; j++) {
            printf(" %c ", board[i][j]);
            if(j < size - 1) printf("|");
        }
        printf("\n");
        if(i < size - 1) {
            for(int k = 0; k < size; k++) {
                printf("---");
                if(k < size - 1) printf("+");
            }
            printf("\n");
        }
    }
    printf("\n");
}
int checkWin(char **board, int size, char player) {
    int i, j;
    // Check rows
    for(i = 0; i < size; i++) {
        int count = 0;
        for(j = 0; j < size; j++) {
            if(board[i][j] == player) count++;
        }
        if(count == size) return 1;
    }
    // Check columns
    for(j = 0; j < size; j++) {
        int count = 0;
        for(i = 0; i < size; i++) {
            if(board[i][j] == player) count++;
        }
        if(count == size) return 1;
    }
    // Check main diagonal
    int count = 0;
    for(i = 0; i < size; i++) {
        if(board[i][i] == player) count++;
    }
    if(count == size) return 1;
    // Check other diagonal
    count = 0;
    for(i = 0; i < size; i++) {
        if(board[i][size - 1 - i] == player) count++;
    }
    if(count == size) return 1;
    return 0;
}

int isDraw(char **board, int size) {
    int i, j;
    for(i = 0; i < size; i++)
        for(j = 0; j < size; j++)
            if(board[i][j] == ' ')
                return 0;
    return 1;
}
void playerMove(char **board, int size, char player) {
    int row, col;
    while(1) {
        printf("Player %c, enter your move (row 1‑%d and column 1‑%d): ", player, size, size);
        if(scanf("%d %d", &row, &col) != 2) {
            while(getchar() != '\n');
            printf("Invalid input. Please enter two numbers.\n");
            continue;
        }
        if(row >= 1 && row <= size && col >= 1 && col <= size && board[row - 1][col - 1] == ' ') {
            board[row - 1][col - 1] = player;
            break;
        } else {
            printf("Invalid move or cell already taken. Try again.\n");
        }
    }
}
int playAgain() {
    char ch;
    printf("Do you want to play again? (Y/N): ");
    while(1) {
        scanf(" %c", &ch);
        ch = toupper(ch);
        if(ch == 'Y') return 1;
        if(ch == 'N') return 0;
        printf("Please enter Y or N: ");
    }
}

int main() {
    int size = DEFAULT_SIZE;
    char **board;
    int i;
    int scoreX = 0, scoreO = 0;
    char currentPlayer;
    // Allocate board
    board = (char **)malloc(size * sizeof(char *));
    for(i = 0; i < size; i++) {
        board[i] = (char *)malloc(size * sizeof(char));
    }

    printf("Tic Tac Toe – Two Player Game (Enhanced)\n");
    printf("Default board size is %d×%d. You may extend this code to ask for custom size.\n", size, size);

    do {
        initializeBoard(board, size);
        currentPlayer = 'X';
        printf("\nStarting new round!\n");

        while(1) {
            printBoard(board, size);
            printf("Score => X : %d   O : %d\n", scoreX, scoreO);
            playerMove(board, size, currentPlayer);

            if(checkWin(board, size, currentPlayer)) {
                printBoard(board, size);
                printf("Congratulations! Player %c wins this round!\n", currentPlayer);
                if(currentPlayer == 'X') scoreX++;
                else scoreO++;
                break;
            }
            if(isDraw(board, size)) {
                printBoard(board, size);
                printf("This round is a draw!\n");
                break;
            }
            // Switch player
            currentPlayer = (currentPlayer == 'X') ? 'O' : 'X';
        }

    } while(playAgain());

    printf("\nFinal Scores => X : %d   O : %d\n", scoreX, scoreO);
    printf("Thanks for playing!\n");

    // Free memory
    for(i = 0; i < size; i++) free(board[i]);
    free(board);
    return 0;
}
