다이나믹 프로그래밍(Dynamic Programming)은 복잡한 문제를 해결하기 위한 컴퓨터 프로그래밍 기법 중 하나다.   
이 기법은 같은 문제가 반복적으로 해결되는 경우에 사용되며, 이전에 계산한 결과를 저장하고 재사용함으로써 중복 계산을 피하고 실행 속도를 높이는 효과가 있다.  
아래는 다이나믹 프로그래밍의 개념, 접근 방법, 구현 방법, 활용 사례 등에 대해 정리한 내용이다.   

# **개념**

- 다이나믹 프로그래밍은 **큰 문제를 작은 부분 문제들의 해를 이용하여 해결**해나가는 기법으로 분할 정복 기법과 유사하다.
- 다이나믹 프로그래밍은 **작은 부분 문제를 한 번만 계산하고 그 결과를 저장**함으로써 중복 계산을 피하고 시간복잡도를 줄일 수 있다.
    - memoization and tabulation (내용 정리 필요)

- **대부분의 다이나믹 프로그래밍 문제는 최적화 문제**이며, 최적화 문제는 가능한 해 중에서 가장 좋은 해를 찾는 문제다.

- **동적계획법 vs 분할 정복**
    
    공통점
    
    - 큰 문제를 작게 쪼개어 가장 작은 단위로 분할하여 문제 해결
    
    차이점
    
    - 동적 계획법: 
    ****- 부분 문제에 중복이 발생하며 해결 방법이 일정함
    - memoization 사용 가능
    - 분할 정복: 
    - 부분 문제들이 중복되지 않으며 해결 방법이 일정하지 않음
    - memoization 사용 불가

# **접근 및 구현 방식**

> 다이나믹 프로그래밍은 보통 **Top-down** 방식 또는 **Bottom-up** 방식으로 접근한다.
> 
- **Top-down** 방식: 큰 문제를 해결하면서 작은 하위 문제를 해결해 나가는 방식
일반적으로 **재귀 함수**와 **memoization**를 이용하여 구현
    - **일반적인 코드 형태**
        
        ```python
        def top_down(n, cache):
            # base case
            if n == 0 or n == 1:
                return 1
        
            # 이미 계산한 값이 있으면 반환
            if cache[n] != 0:
                return cache[n]
        
            # 계산하지 않은 값이면 계산하고 저장
            cache[n] = top_down(n-1, cache) + top_down(n-2, cache)
        
            return cache[n]
        
        n = 10
        cache = [0] * (n + 1)
        top_down(n, cache)
        ```
        
- **Bottom-up** 방식은 작은 하위 문제부터 해결하며, 그 결과를 이용하여 점차 큰 문제를 해결하는 방식 
일반적으로 **반복문**과 **tabulation**을 이용하여 구현
    - **일반적인 코드 형태**
        
        ```python
        def bottom_up(n):
        		# 부분 문제들의 해를 저장해 놓는 배열
            cache = [0] * n
        
            # base case 초기화
        		''' 코드 블록 '''
            cache[0] = 1
            cache[1] = 1
        
            # bottom-up approach
            for i in range(2, n + 1):
        				''' 코드 블록 '''
                cache[i] = cache[i-1] + cache[i-2]
        
            return cache[n]
        ```
        

# 라이브 코딩

주석을 포함한 정답 코드 추가

기본 문제: 1463

응용 문제: 12865

# 문제 유형 판단 기준

코딩 테스트에서 다이나믹 프로그래밍으로 해결해야하는 문제인지를 판단하는 것은 문제를 이해하고 푸는 데 필요한 경험과 지식에 따라 달라집니다. 일반적으로 다이나믹 프로그래밍을 사용해야 하는 문제는 다음과 같은 특징을 가집니다.

1. **큰 문제를 작은 문제로 나눌 수 있습니다.**
2. **작은 문제의 해결 방법이 일정합니다.**
3. **중복 계산이 발생합니다.**

따라서, 코딩 테스트에서 다이나믹 프로그래밍으로 해결해야하는 문제는 위 세 가지 특징을 가진 문제일 가능성이 높습니다.

또한, 문제에 **"최소", "최대", "최적", "가장 긴"** 등의 키워드가 있거나, 부분 문제의 최적해가 전체 문제의 최적해와 같은 경우에도 다이나믹 프로그래밍을 사용하여 해결할 수 있습니다.

### DP vs Greedy (유사 문제)

[1202번: 보석 도둑 (https://www.acmicpc.net/problem/1202)](https://www.acmicpc.net/problem/1202)

[12865번: 평범한 배낭 (https://www.acmicpc.net/problem/12865)](https://www.acmicpc.net/problem/12865)

- gpt 선생님의 답변
    
    <img width="811" alt="스크린샷 2023-03-27 오후 1 52 42" src="https://user-images.githubusercontent.com/63584190/227906679-8c9862cb-7062-42ad-b8ea-765d114bda96.png">

    

### DP vs Greedy (효율성)

[1781번: 컵라면 (https://www.acmicpc.net/problem/1781)](https://www.acmicpc.net/problem/1781)

- gpt 선생님의 답변
    
    <img width="838" alt="스크린샷 2023-03-27 오후 1 54 04" src="https://user-images.githubusercontent.com/63584190/227906870-d9ee6b3c-efb0-43d0-9801-82bd37226bd3.png">

    

### 그리디와 dp 구분 방법

[글 읽기 - 문제를 풀때 dp로 풀어야할지 그리디로 풀어야할지 어떻게 구분하나요](https://www.acmicpc.net/board/view/46178)

- 정해가 동적 계획법인데 그리디로 도전하면 → **반례로 인해 틀리게 될 것**
- 정해가 그리디인데 동적 계획법으로 접근하면 → **시간 복잡도나 공간 복잡도 상으로 문제 발생**

코테에서 헷갈리면, dp로 접근해야 부분점수라도 받지 않을까..?

# 문제 추천

## 대표 유형 (+ 추천)

1. [[1463] 1로 만들기: 가장 기본적인 DP 문제](https://www.acmicpc.net/problem/1463)
2. [[1904] 01타일: 가장 기본적인 DP 문제](https://www.acmicpc.net/problem/1463)
3. [[11053] 가장 긴 증가하는 부분 수열: LIS(Longest Increasing Subsequence) 문제](https://www.acmicpc.net/problem/11053)
4. [[1932] 정수 삼각형: 2차원 DP 문제](https://www.acmicpc.net/problem/1932)
5. [[1912] 연속합: 최대 연속 부분 합 문제](https://www.acmicpc.net/problem/1912)
6. [[12865] 평범한 배낭: 배낭 문제](https://www.acmicpc.net/problem/12865)
7. [[9251] LCS(Longest Common Subsequence): 문자열 DP 문제](https://www.acmicpc.net/problem/9251)
8. [[9252] LCS 2: LCS(Longest Common Subsequence) 문제](https://www.acmicpc.net/problem/9252)
9. [[2293] 동전 1](https://www.acmicpc.net/problem/2293)
10. [[2294] 동전 2](https://www.acmicpc.net/problem/2294)
11. [[11049] 행렬 곱셈 순서](https://www.acmicpc.net/problem/11049)
12. [[11066] 파일 합치기](https://www.acmicpc.net/problem/11066)
13. *[[2618] 경찰차: 도전문제!](https://www.acmicpc.net/problem/2618)

가장 ~ 수열 시리즈는 다 풀어보면 좋을지도..?

## 연습 문제 (백준 - 알고리즘 분류)

> *골드를 풀기 전 **실버 문제 10개** 정도 먼저 풀어보는 것을 추천!*   
>[https://www.acmicpc.net/problemset?sort=ac_desc&algo=25](https://www.acmicpc.net/problemset?sort=ac_desc&algo=25)