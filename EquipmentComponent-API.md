# EquipmentComponent API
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

# Usages
![EquipmentComponent Dependency](https://user-images.githubusercontent.com/59055049/215332934-1ea8e885-ebf8-4120-a2fe-aa01f9a8f019.png)
