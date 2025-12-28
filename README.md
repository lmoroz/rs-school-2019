# Info

Этот репозиторий был создан в рамках обучения в **EPAM Rolling Scopes School (Frontend)**.

На момент прохождения курса у меня уже было более 16 лет опыта в web-разработке. Основная часть этого опыта — фриланс и работа в небольших локальных командах, где я часто была единственным разработчиком и отвечала за все технические решения.

Цель участия в школе:
- систематизировать и дополнить уже имеющиеся знания и навыки
- закрыть пробелы в современных frontend-подходах
- освоить корпоративные практики разработки
- научиться работать в условиях командной разработки, code review и формализованных процессов

-------------------

### Tic Tac Toe

---
⚠️ DO NOT SUBMIT PRS WITH SOLUTIONS TO THIS REPO ⚠️

### Description

Your task is to implement `TicTacToe` class

#### Methods:

##### `getCurrentPlayerSymbol()`
should return `x` or `o`

##### `nextTurn(row, col)`
should properly update class state (change current player, update marks storage etc.)

##### `isFinished()`
should return true if game is finished (e.g. there is a winner or it is a draw)

##### `getWinner()`
should return winner symbol (`x` or `o`) or null if there is no winner yet

##### `noMoreTurns()`
should return true if there is no more fields to place a `x` or `o`

##### `isDraw()`
should return true if there is no more turns and no winner

##### `getFieldValue(row, col)`
should return `matrix[row][col]` value (if any) or `null`

### Prerequisites
1. Install [Node.js](https://nodejs.org/en/download/)   
2. Fork this repository: https://github.com/rolling-scopes-school/tick-tac-toe/
3. Clone your newly created repo: https://github.com/<%your_github_username%>/tick-tac-toe/  
4. Go to folder `tick-tac-toe`  
5. To install all dependencies use [`npm install`](https://docs.npmjs.com/cli/install)  
6. Run `npm test` in command line or you can run tests in browser with `npm start` and open http://localhost:8080
7. You will see the number of passing and failing tests. 100% of passing tests is equal to 100p in score  

---

### Submit to [rs app](https://app.rs.school)
1. Open [rs app](https://app.rs.school) and login
2. Go to [submit task page](https://app.rs.school/course/submit-task?course=rs-2019-q3)
3. Select your task (tick-tac-toe)
4. Press the submit button and enjoy

---

© [lesnitsky](https://github.com/lesnitsky)
