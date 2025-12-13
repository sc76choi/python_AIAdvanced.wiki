# Pandas 데이터 처리하기
## Panda의 개념

#### NumPy : 연산	

#### Pandas : 데이터 처리/합산/병합
 - 테이블 형태 데이터 처리 특화(행,열)

#### Series(1차원), DataFrame(2차원) 구조제공
 - DataFrame은 Serise의 결합 형태
 - 다양한 데이터의 분석과 전처리에 유용

#### 기본 DataFrame 생성
```python
# 기본 DataFrame 생성
data = {
    'name': ['김철수', '이영희', '박민수', '정수진', '최동현'],
    'department': ['AI개발팀', '데이터팀', 'AI개발팀', '데이터팀', 'AI개발팀'],
    'experience': [3,5,2,7,4],
    'skills': ['Python, ML', 'Python, SQL', 'Java, Python', 'R, Python', 'Python, DL']
}
df = pd.DataFrame(data)
```


#### DataFrame의 특징
```python
df.shspe : 데이터프레임의 크기(행,열) 확인가능
df.columns : 컬럼 이름 확인 가능
df.info() : 데이터 구조 요약 제공
df.describe() : 기본적인 통계분석 결과 제공
```

#### CSV/JSON/XLSX 파일 로드에 특화된 Pandas
 - pandas는 CSV, JSON, XLS 파일 불러오기에 특화됨
 - 파일로드: pd.read_csv(), pd.read_json()
 - 파일세이브: df.to_csv(), dt.to_json()
 
#### 데이터 선택과 필터
 - 조건식 기반 데이터 필터링
```df[(df['age'] >= 20) & (df['gender'] == 'mail)]```

####  파생변수: dictionary와 유사한 방식으로 추가
 - 데이터 값 변환, 함수 적용, 새로운 컬럼 생성 가능
    - `df['level'] = df['age'].apply(lamda x: '성인' if x > 20 else '미성년')`
      - level 값 = 성인 혹은 미성년의 값을 가지는 Categorycal Data

    - `df['has_python] = df['skills].str.contains("Python")`
      - has_python 값 = 'skills'항의 "Python" 포함에 따라 True/False를 갖는 Boolean Data

    - `df['skills_count'] = df['skills'].str.split(',').str.len()`
      - str로 항목 중 ','를 구분자로 갯수를 반

#### groupby
 - 특정 기준으로 묶어서 통계 계산

#### agg
 - 여러 연산을 한번에 수행

#### 텍스트 데이터
- 텍스트 길이: `str.len()`
- 단어수: `.str.split().str.len()`

#### 시계열 데이터
 - 변환: `dt.to_datetime()`
 - 속성: `dt.year, dt.month, dt.hour`

## Pandas의 고급 데이터 처리
### 병합/조인
#### 피벗 테이블
- pivot_table(): 행.열 기준 데이터 요약
  - `pivot = df.pivot_table(values='age', index='department', aggfunc='mea')`
- DataFrame 생성 및 파일 입추력 (CSV, JSON)
- 컬럼.행 선택, 조건 필터링
- `apply/str` 메서드로 데이터 변환
- `groupby/agg`로 그룹별 통계
- 데이터 병합, 피벗테이블 작성

#### 기본 문자열 처리
```
# 문자열 처리
print(df['skills'].str.split(','))

for idx, row in df.iterrows():
    print(f"{row['name']}: {row['skills']}")
```



