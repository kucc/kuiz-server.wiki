![스키마](https://user-images.githubusercontent.com/37537202/107509230-949e0980-6be5-11eb-9ec6-035b6adba471.png)



# 📝 user 사용자 모델
- **id** : 식별자
- **name** : 사용자 이름
- **email** : 사용자 이메일
- **point** : 사용자가 얻은 포인트
- **level** : 사용자 레벨 (기본 0)
- **isMember** : kucc멤버 여부 (기본 false)


# 📝 category 카테고리 모델
- **id** : 식별자
- **name** : 카테고리 이름
- **topic** : 카테고리 주제

# 📝 quizBook 문제집 모델
- **id** : 식별자
- **categoryId** : 카테고리 id
- **title** : 제목 
- **ownerId** : 문제집을 만든 사용자 id
- **ownerName** : 문제집을 만든 사용자 이름
- **quizCount** : 문제집의 문제 개수
- **solvedCount** : 문제집을 푼 사용자 수
- **likeCount** : 문제집 좋아요 수
- **createdAt** : 문제집 생성 시각 
- **completed** : 문제집 완성 여부 (임시저장 기능용) (기본 false)

# 📝 quiz 문제 모델
- **id** : 식별자
- **quizBookId** : 문제집 id
- **quextion** : 문제 내용
- **answer** : 정답
- **option1** : 객관식 선택지1
- **option2** : 객관식 선택지2
- **option3** : 객관식 선택지3
- **option4** : 객관식 선택지4
- **imageURL** : 이미지url
- **description** : 해설
- **isChoice** : 객관식 여부 (기본 false)

# 📝 ~~user_solve_quizBook~~ userSolveQuizBook 문제집-사용자 모델
- **id** : 식별자
- **userId** : 사용자 id
- **quizBookId** : 문제집 id
- **savedQuizId** : 사용자가 풀고있는 문제 id (풀고있는 문제집 기능용)
- **completed** : 사용자의 문제집 모두 풀었는지 여부 (기본 false)
- **~~likes~~liked** : 사용자의 문제집 좋아요 여부 (기본 false)