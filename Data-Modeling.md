### NMF (Non-negative Matrix Factorization) 소개

- 비음수 행렬 분해, NMF
    - Non-negative Matrix Factorization은 Matrix Factorization의 한 종류로, 분해된 행렬 ( P )와 ( Q )의 모든 요소가 비음수(0 또는 양수)라는 제약 조건이 있는 방법
    - 데이터가 자연수나 비음수로 구성되어 있을 때 유용
    
- **Matrix Factorization과 NMF의 주요 차이점**

<img src="https://github.com/ksua0923/dontpergetme/blob/main/readme_photos/ppt/DM1.png" width="600px;">


### Cosine Similarity

- 유사도 측정 방법: Cosine Similarity
    
<img src="https://github.com/ksua0923/dontpergetme/blob/main/readme_photos/ppt/DM2.png" width="600px;">

    
    - 벡터와 벡터 간의 유사도를 비교할 때 두 벡터 간의 사잇각을 구해서 얼마나 유사한지 수치로 나타낸 방법
    - 우리 프로젝트의 경우, 향수 노트와 무드 키워드 간의 코사인 유사도를 측정