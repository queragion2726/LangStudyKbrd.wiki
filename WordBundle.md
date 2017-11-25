# 단어 번들
단어를 품사를 기준으로 묶어 놓은 클래스

## 필드 목록
```java
private Dictionary<Integer, WordData> wordDataDictionary;
// Integer(품사)를 key값으로 가지는, 단어 데이터들의 사전
private String wordString;
// 해당 번들이 가지고 있는 단어 스트링
```
## 함수 목록

```java
1. public WordData findWordByParts(int partOfSpeech)
```
품사를 기준으로 WordData를 찾아내어 반환합니다.
만약 해당하는 품사가 존재하지 않으면 null을 반환합니다.

```java
2. public Enumeration<WordData> getWordDatas()
```
순차 접근 가능한 WordData들을 Enumeration 형식으로 반환합니다.
다음과 같은 방법으로 사용할 수 있습니다.
```java
Enumeration<WordData> e;
while(e.hasMoreElements()){
  System.out.println("단어 : " + e.nextElement());
}
```

## 생성자
```java
public WordBundle(WordData... words)
```
WordData들을 입력받아 WordBundle을 생성합니다.
같은 영어단어여야만 하며, 다른 철자의 영어단어가 같이 들어올 경우,
런타임 에러를 발생시킵니다.