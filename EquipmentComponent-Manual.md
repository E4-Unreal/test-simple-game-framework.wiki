## 사용법
### 1. 프로젝트 설정
- ThirdPersonGameplayTags 등록
    - DefaultEngine.ini의 AssetManagerClassName을 ThirdPersonAssetManager로 변경
- 에디터 > 프로젝트 세팅 > 게임플레이 태그 테이블 목록 추가
    - DT_MainActive_EquipmentSlotTags
    - DT_SubActive_EquipmentSlotTags
    - DT_Passive_EquipmentSlotTags
    - DT_EquipmentSocketTags
### 2. EquipmentComponent 설정을 위한 데이터 애셋 생성
- DA_ESL_Sample
- DA_ESO_SampleSkeletalMesh
### 3. 적용
- 캐릭터에 EquipmentComponent 추가
- EquipmentComponent 설정
    - Equipment Slots : DA_ESL_Sample
    - Equipment Sockets : DA_ESO_SampleSkeletalMesh

## 예시
### 1. 프로젝트 설정
```cpp
// DefaultEngine.ini

[/Script/Engine.Engine]
AssetManagerClassName=/Script/ThirdPerson.ThirdPersonAssetManager
```
![image](https://user-images.githubusercontent.com/59055049/215336148-6a03fe13-1ea3-48a1-8cb6-3421e90bce74.png)

### 2. EquipmentComponent 설정을 위한 데이터 애셋 생성

---
DA_ESL_Sample

![image](https://user-images.githubusercontent.com/59055049/215336198-ec27e8f5-a127-40aa-8663-98d7aae0fe45.png)

---
DA_ESO_SampleSkeletalMesh

![image](https://user-images.githubusercontent.com/59055049/215336224-1a9cfaf9-be44-4259-9fd5-f5dc570c5fc6.png)

### 3. 적용
![image](https://user-images.githubusercontent.com/59055049/215336438-f68bf5df-1054-438d-a67d-381f74e3c16a.png)
