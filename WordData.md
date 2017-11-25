# 단어 데이터

## 내부 필드
```java
private String wordString // 영어 단어 문자열
private int partOfSpeech // 단어 품사
private String[] meanings // 단어 뜻 들
```

## 상수 필드
```java
public final static int NOUN = 1;
public final static int VERB = 2;
public final static int A = 3;
public final static int ADV = 4;
public final static int CONJ = 5;
```

## 함수 목록

### Getter
```java
public String getWordsString()
public String[] getMeanings()
public int getPartOfSpeech()
```

## 생성자
```java
public WordData(String wordString, int partOfSpeech, String... meanings)
```