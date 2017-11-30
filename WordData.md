# 단어 데이터

## 내부 필드
```java
private String wordString // 영어 단어 문자열
private int partOfSpeech // 단어 품사
private ArrayList<String> meanings // 단어 뜻 들
```

## 상수 필드
```java
public final static int NOUN = 1;
public final static int VERB = 2;
public final static int A = 3;
public final static int ADV = 4;
public final static int CONJ = 5;
public final static HashMap<String, Integer> POS_STRMAP; // 캠브릿지 사전에서 사용하는 품사 String > int로 바꿔줍니다.
```

## 함수 목록
Getter만 존재

## 생성자
```java
public WordData(String wordString, int partOfSpeech, String... meanings)
```