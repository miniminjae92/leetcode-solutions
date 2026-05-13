# 풀이 회고

## 핵심 아이디어

배열을 한 번 순회하면서, 현재 숫자와 더해서 `target`이 되는 "보완 값(complement)"이 이미 등장했는지를 HashMap에서 O(1)로 확인한다. 핵심은 **순회하면서 동시에 Map을 채운다**는 점이다. 덕분에 이전에 본 숫자들만 Map에 존재하므로, 자기 자신을 짝으로 선택하는 오류가 자연스럽게 방지된다. 정답이 반드시 하나 존재한다는 제약 조건 덕분에 순회가 끝나기 전에 항상 답을 찾아 반환할 수 있다.

## 사용된 자료구조 / 알고리즘

- **Hash Map** (HashMap): 숫자 값 → 인덱스 매핑을 통한 O(1) 조회
- **단일 순회(Single Pass)**: 배열을 한 번만 탐색하는 선형 탐색

## 복잡도 분석

- **시간 복잡도**: O(n)
  - 배열을 단 한 번 순회하며, 각 원소마다 HashMap 조회/삽입이 평균 O(1)이므로 전체 O(n)
- **공간 복잡도**: O(n)
  - 최악의 경우 배열의 모든 원소를 HashMap에 저장해야 하므로 O(n)의 추가 공간 필요

## 개선된 코드

```java
import java.util.HashMap;
import java.util.Map;

class Solution {

    // 값(value) → 인덱스(index) 매핑을 저장하는 해시 맵
    // 이미 방문한 숫자를 빠르게 조회하기 위해 사용
    private static final int NOT_FOUND = -1;

    public int[] twoSum(int[] nums, int target) {
        // 각 숫자의 값을 키, 해당 인덱스를 값으로 저장하는 맵
        Map<Integer, Integer> indexByValue = new HashMap<>();

        for (int currentIndex = 0; currentIndex < nums.length; currentIndex++) {
            int currentValue = nums[currentIndex];

            // target에서 현재 값을 뺀 "필요한 보완 값" 계산
            int complement = target - currentValue;

            // 보완 값이 이전에 등장한 적 있는지 확인
            if (indexByValue.containsKey(complement)) {
                int complementIndex = indexByValue.get(complement);
                // 보완 값의 인덱스와 현재 인덱스를 함께 반환
                return new int[] { complementIndex, currentIndex };
            }

            // 현재 값을 맵에 저장 (이후 순회에서 보완 값으로 참조될 수 있음)
            indexByValue.put(currentValue, currentIndex);
        }

        // 문제 조건상 항상 정답이 존재하므로 이 지점에 도달하지 않음
        return new int[] {};
    }
}
```

## 다른 접근

**1. 브루트 포스 (Brute Force) — O(n²) / O(1)**
이중 for 루프로 모든 숫자 쌍을 확인해 합이 `target`인 경우를 찾는다. 추가 공간이 전혀 필요 없다는 장점이 있지만, 시간 복잡도가 O(n²)으로 배열이 클수록 매우 느려진다. 코드는 단순하지만 심화 문제의 요구 조건(O(n²) 미만)을 충족하지 못한다.

**2. 정렬 + 투 포인터 (Two Pointers) — O(n log n) / O(n)**
배열을 값 기준으로 정렬한 뒤 양 끝에서 포인터를 좁혀가며 합을 확인한다. 시간 복잡도는 O(n log n)으로 브루트 포스보다 빠르지만, 정렬 과정에서 원래 인덱스 정보가 사라지므로 인덱스를 함께 보존하는 별도 작업이 필요하다. HashMap 풀이보다 코드가 복잡해지며 시간 복잡도도 더 느리다.

## 비슷한 문제

- **LeetCode 167** - Two Sum II (Input Array Is Sorted): 정렬된 배열에서 두 수의 합을 투 포인터로 찾는 문제
- **LeetCode 15** - 3Sum: 세 수의 합이 0이 되는 모든 조합을 찾는 Two Sum의 확장 문제
- **LeetCode 560** - Subarray Sum Equals K: 합이 K가 되는 부분 배열의 개수를 HashMap으로 찾는 유사한 패턴