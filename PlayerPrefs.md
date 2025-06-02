# 기본 사용법
PlayerPrefs.GetInt([string], [default value]);

PlayerPrefs.SetInt([string], [value]);

Float의 경우 Int -> Float<br><br>



**작성후 반드시 PlayerPrefs.Save();로 저장해주어야 저장됨**<br><br>

# 현재 존재하는 PlayerPrefs 목록

## [Float]

- "Volume" : 0~1

## [Int]

- "NewMapToUnlock" : mapIndex
- "ShouldUnlockNewMap" : 1(true), 0(false)
- "Best" + index : -1(No best score for the map now), 1~무한
- "GPA" + index : 0(F)~12(A+)
- "MapUnlocked" + index : 0(Locked), 1(Unlocked)
