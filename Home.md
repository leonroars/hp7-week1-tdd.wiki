# 4. TDD 개발

## 4.1 Test Scenarios 설계

### 4.1.1 포인트 충전

#### **기능 설명**
> - 사용자의 포인트 잔액을 조회합니다.
> - 그리고 해당 잔액을 Request Body에 담긴 `amount`만큼 증가시킵니다. 

#### **HTTP Request Description**
> - **End-point:** `/point/{id}/charge`
> - **Path Variable:** `long` 타입의 User ID
> - **Request Body:** 충전할 포인트 금액을 나타내는 `long` 타입의 `amount`

#### Test Scenarios

현재 과제 요구사항 상 수정이 허용되지 않는 `UserPoint` 클래스의 `selectById()` 메서드를 살펴보면\
일치하는 ID를 가진 회원이 `table` 에 존재하지 않는 경우 해당 ID와 포인트 0점 갖는 새로운 `User`를 추가함을 알 수 있다.

따라서 위의 설정 사항을 테스트 시나리오 작성 시에도 반영하도록 한다.

##### _Case I. 비동시성 시나리오_
> **Given(사전 조건)**
> - `UserPointTable`이 존재한다.
> - `UserPointTable.selectById(userId)` 메서드는 호출 시 다음과 같은 결과를 반환한다.
>   - a) 일치 회원 존재 : 해당 User ID를 Key 로 활용하여 함께 매핑된 해당 유저의 포인트 잔액을 `UserPoint`에 담아 반환한다.
>   - b) 일치 회원 존재 X : 포인트 잔액 0원을 갖는 새로운 `UserPoint` 생성하여 `table`에 추가 후 이를 반환한다.
> - `UserPointTable.insertOrUpdate(userId, amount)` 메서드는 호출 시 다음과 같은 결과를 반환한다.
>   - 1) 해당 userId와 amount 를 필드값으로 갖는 `UserPoint` 객체 인스턴스를 생성한다.
>   - 2) 이를 `table` 에 삽입한다. 이미 해당 userId 를 키로 갖는 Entry 존재할 시 Value에 해당하는 `UserPoint` 객체를 새로운 것으로 갱신한다.
> 
> **When(행위)**
>   - `UserPointTable.selectById(userId)`를 호출하여 반환된 `UserPoint` 인스턴스를 확보한다.
>   - 새로운 포인트 잔액인 `long newAmount` 변수 선언 후 해당 변수에 확보한 (`UserPoint` 잔액 + 요청으로 전달받은 `amount`)를 담는다.
>   - `UserPointTable.insertOrUpdate(userId, newAmount)`를 호출한다.
> 
> **Then(결과)**
>   - `UserPointTable.selectById(userId)` 호출 시 반환한 `amount`가 `newAmount`와 같은지 비교한다.  

##### _Case II. 동시성 시나리오_

___