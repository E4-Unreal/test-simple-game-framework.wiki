# Wiki Update
Last Commit
- 2023.01.16
- Merge pull request #15 from Eu4ng/feature/inventory

# 설명
- 필드에 드랍되는 아이템 액터
- 아이템 정보 및 씬 컴포넌트 정보는 데이터 에셋 활용
- 상호작용 시 플레이어가 SphereComponent에 Overlapping 되어있으면 AddItemToInteractor 호출
- 아이템 정보를 확인해서 장비템이면 플레이어의 EquipmentComponent에서 AddItem 호출, 그외에는 InventoryCompoinent에서 AddItem 호출

# 관련 Wiki
- 상호작용 시스템
    - [InteractionComonent](https://github.com/Eu4ng/simpleFramework/wiki/InteractionComponent)
- 인벤토리 시스템
    - [InventoryComponent](https://github.com/Eu4ng/simpleFramework/wiki/InventoryComponent)

# 클래스 다이어그램
![ClassDiagram - PickupItem](https://user-images.githubusercontent.com/59055049/212592443-26397cef-ab3d-4859-a6dd-1808cebc1cd9.png)


