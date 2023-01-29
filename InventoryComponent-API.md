- void Init(int32 InventorySlots);
- bool AddItem(class UItemDefinition* ItemDefinition, int32& ItemCount);
- bool GetItemByCount(class UItemDefinition* ItemDefinition, int32 NeedCount, int32& AvailableCount);
- bool RemoveInventoryItemByIndex(int32 Index, int32 Count);
- bool SwapItems(int32 SourceIndex, int32 DestinationIndex);
- int32 GetMaxInventorySlots() const { return MaxInventorySlots; }
- TArray<FInventoryItem> GetInventory() const { return Inventory; }

## Event Dispatchers
- FInventoryDelegate OnUpdate;