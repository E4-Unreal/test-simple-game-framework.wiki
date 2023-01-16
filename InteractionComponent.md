# Wiki Update
Last Commit
- 2023.01.16
- Merge pull request #15 from Eu4ng/feature/inventory

# 설명
- 상호작용을 담당하는 액터 컴포넌트
- 플레이어에 부착되어 플레이어 카메라로부터 SphereTraceByChannel을 통해 바라보고 있는 Actor를 탐지
    - BindCamera
    - DetectActor
- 탐지된 Actor에 Interactable 인터페이스가 구현되어 있다면 해당 액터의 상호작용 액션 호출
    - Interact
    - IInteractable::Execute_Interact

# 관련 Wiki

# 클래스 다이어그램
![ClassDiagram - InteractionComponent_ClassDiagram](https://user-images.githubusercontent.com/59055049/210757427-afa6ee8d-33b5-4730-b3d8-203741fae6b7.png)
