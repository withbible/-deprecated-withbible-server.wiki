## 배경

어떤 목차의 마지막 챕터번호의 퀴즈 갯수는 고정된 갯수 미만일 수 있습니다. 이 상태에서 사용자의 선택기록이 들어왔습니다.

```
# quiz_user_option 테이블

question_seq|user_seq|question_option_seq|
------------+--------+-------------------+
          33|      26|                206|
          38|      26|                276|
```

그리고 퀴즈(question_seq = 40)가 새로 삽입되었습니다. 마지막 챕터번호의 퀴즈 갯수는 고정된 갯수를 채우게 되었습니다. 

프론트 단에서는 선택기록을 조회하고 UPDATE 행위와 다음과 같은 요청바디를 보냈지만,

```
{
...
"bulk": {
    "33": 206,
    "38": 276,
    "40": 285
  }
}
```

question_seq = 40 을 조건에서 찾을 수 없기 때문에 UPDATE 를 할 수 없습니다.

```sql
UPDATE quiz_user_option AS uo
JOIN(

  SELECT
    33 AS question_seq,
    206 AS new_question_option_seq
UNION ALL
  SELECT
    38 AS question_seq,
    276 AS new_question_option_seq
UNION ALL
  SELECT
    40 AS question_seq,
    285 AS new_question_option_seq

) AS vals
ON uo.question_seq = vals.question_seq
SET question_option_seq = new_question_option_seq
WHERE uo.user_seq = 26
AND uo.chapter_seq = 42;
```

## 해결

만족된 조건이 없으면 생성을 해주는 쿼리를 사용함으로써 해결하였습니다.

```sql
INSERT INTO quiz_user_option
  (question_seq, question_option_seq, user_seq, chapter_seq)
VALUES
  (33, 206, 26, 42),(38, 276, 26, 42),(40, 285, 26, 42)
ON DUPLICATE KEY UPDATE
  question_seq = VALUES(question_seq),
  question_option_seq = VALUES(question_option_seq),
  user_seq = VALUES(user_seq),
  chapter_seq = VALUES(chapter_seq);
```
