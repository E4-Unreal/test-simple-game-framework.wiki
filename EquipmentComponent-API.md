## Equipment
- AEquipment* GetEquipment(FEquipmentSlot Slot)
- AEquipment* GetCurrentEquipment()

## EquipmentDefinition
- bool CanEquip(UEquipmentDefinition* NewEquipment)
- bool AddEquipment(UEquipmentDefinition* NewEquipment)
- UEquipmentDefinition* GetEquipmentDefinition(FEquipmentSlot Slot)
- UEquipmentDefinition* GetCurrentEquipmentDefinition(FEquipmentSlot Slot)

## InputAction
- bool SelectEquipment(FEquipmentSlot SelectedSlot)

## UI
- UEquipmentDefinition* RemoveEquipmentItem(FEquipmentSlot EquipmentSlot)
- bool SwapEquipmentItems(FEquipmentSlot OriginSlot, FEquipmentSlot DestSlot)

## Event Dispatchers
- FEquipmentDelegate OnEquipmentUpdate
- FEquipmentDelegate OnEquipmentSelected
- FEquipmentDelegate OnEquipmentSwapped

---

# Related Classes
![EquipmentComponent Dependency](https://user-images.githubusercontent.com/59055049/215333528-1e5059ae-93fd-440f-b3f2-f06b86e1bf2d.png)
