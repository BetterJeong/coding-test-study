# 코딩 테스트 공부

백준, 프로그래머스, 인프런 강의의 알고리즘 문제를 풀어 올린 저장소입니다. 문제마다 파일이나 폴더를 하나씩 두었습니다.

- 기간: 2022.06 ~ 2026.01
- 기술: Java, Python

## 구성

| 경로 | 내용 |
| --- | --- |
| `BOJ/python/` | 백준 Python 풀이 289문제. 파일 이름은 `p<문제 번호>.py`입니다. 대회 문제 1개는 `제1회 유틸컵 - Chapter 2/`에 있습니다. |
| `BOJ/java/` | 백준 Java 풀이 153문제. 문제마다 `p<문제 번호>/src/Main.java` 폴더를 둡니다. |
| `BOJ/java/p<문제 번호>-2/` | 다시 푼 문제 3개(1546, 1874, 11720) |
| `BOJ/java/2023-KSA-Automata-Winter-Contest/`, `BOJ/java/AGCU-2023-1/` | 대회 문제 풀이 6개(pA~pD, A~B) |
| `programmers/pythonProject/` | 프로그래머스 Python 풀이 2문제(H-Index, 가장 큰 수) |
| `inflearnJavaAlgorithm/` | 인프런 자바 알고리즘 문제풀이 강의의 1장 12문제, 2장 3문제. `ch<장>-<번호>/src/Main.java` |

- 백준은 문제 번호로 세면 두 언어를 합쳐 435문제이고, 그중 7문제는 Java와 Python으로 모두 풀었습니다.
- 몇몇 폴더에는 풀이 메모(`로직.txt`, `로직.md`)나 다른 방식의 풀이(`Main2.java`)가 함께 있습니다.
- 2025년 12월부터 올린 Java 풀이는 폴더마다 Gradle 프로젝트(`src/main/java/Main.java`)로 되어 있습니다.

언어별로 푼 시기는 다음과 같습니다.

| 구분 | 시기 |
| --- | --- |
| 인프런 Java | 2022.07 |
| 백준 Java | 2022.06 ~ 2023.05, 2025.12 ~ 2026.01 |
| 프로그래머스 Python | 2023.05 ~ 2023.06 |
| 백준 Python | 2023.05 ~ 2025.07 |

## 실행 방법

풀이는 모두 표준 입력으로 문제 입력을 받습니다. 예제 입력을 파일로 저장해 넘기면 됩니다.

```bash
python BOJ/python/p1010.py < input.txt

javac -encoding UTF-8 -d out BOJ/java/p1003/src/Main.java
java -cp out Main < input.txt
```

## 참고

- 블로그 풀이: [[백준] 11558번 The Game of Death (Python)](https://betterjeong.github.io/baekjoon/24111201/)
- 블로그 풀이: [[백준] 1951번 활자 (Python)](https://betterjeong.github.io/baekjoon/25021701/)
