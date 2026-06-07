# codsoft-task-2
import math

# Initialize the board
board = [' ' for _ in range(9)]

def print_board():
    for row in [board[i*3:(i+1)*3] for i in range(3)]:
        print('| ' + ' | '.join(row) + ' |')

def check_winner(b, player):
    win_states = [
        [0, 1, 2], [3, 4, 5], [6, 7, 8], # Rows
        [0, 3, 6], [1, 4, 7], [2, 5, 8], # Columns
        [0, 4, 8], [2, 4, 6]             # Diagonals
    ]
    return [player, player, player] in [ [b[i] for i in state] for state in win_states ]

def board_full(b):
    return ' ' not in b

# Minimax algorithm
def minimax(state, depth, is_maximizing):
    if check_winner(state, 'O'): # AI wins
        return 1
    if check_winner(state, 'X'): # Human wins
        return -1
    if board_full(state):        # Tie
        return 0

    if is_maximizing:
        best_score = -math.inf
        for i in range(9):
            if state[i] == ' ':
                state[i] = 'O'
                score = minimax(state, depth + 1, False)
                state[i] = ' '
                best_score = max(score, best_score)
        return best_score
    else:
        best_score = math.inf
        for i in range(9):
            if state[i] == ' ':
                state[i] = 'X'
                score = minimax(state, depth + 1, True)
                state[i] = ' '
                best_score = min(score, best_score)
        return best_score

def ai_move():
    best_score = -math.inf
    move = 0
    for i in range(9):
        if board[i] == ' ':
            board[i] = 'O'
            score = minimax(board, 0, False)
            board[i] = ' '
            if score > best_score:
                best_score = score
                move = i
    board[move] = 'O'

# Game loop
print("Welcome to Tic-Tac-Toe! You are 'X', AI is 'O'. Enter 0-8 to play.")
print_board()

while not board_full(board):
    if not check_winner(board, 'O'):
        try:
            player_move = int(input("Your move (0-8): "))
            if board[player_move] != ' ':
                print("Spot taken! Try again.")
                continue
            board[player_move] = 'X'
        except (ValueError, IndexError):
            print("Invalid input. Enter a number between 0 and 8.")
            continue
    else:
        print("AI wins!")
        break

    if check_winner(board, 'X'):
        print("You win!") # Statistically impossible if AI goes first/plays perfectly
        break
        
    if board_full(board):
        print_board()
        print("It's a tie!")
        break

    print("\nAI is thinking...")
    ai_move()
    print_board()
    
    if check_winner(board, 'O'):
        print("AI wins!")
        breakpython