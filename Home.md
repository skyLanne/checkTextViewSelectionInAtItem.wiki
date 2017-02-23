NSArray *allAtItem = [self.atCache allAtUid:textv.text];
    NSRange selectionRange = textv.selectedRange;
    NSInteger selectionRangeLocal = selectionRange.location;
    NSInteger selectionRangeLength = selectionRange.length;
    if (allAtItem.count > 0) {
        for (KKInputAtItem *atItem in allAtItem) {
            NSUInteger itemEndLocal = atItem.range.length + atItem.range.location;
            NSUInteger itemRangeLocal = atItem.range.location;
            NSUInteger itemRangeLength = atItem.range.length;
            if (selectionRangeLength > 0) {
                
                if (selectionRangeLocal <= itemRangeLocal && (selectionRangeLocal + selectionRangeLength) <= itemEndLocal) {
                    if ((selectionRangeLocal + selectionRangeLength) <= itemRangeLocal || (selectionRangeLocal + selectionRangeLength) > itemEndLocal) {
                        textv.selectedRange = NSMakeRange(selectionRangeLocal, selectionRangeLength);
                        break;
                    }
                    
                    textv.selectedRange = NSMakeRange(selectionRangeLocal, itemRangeLocal - selectionRangeLocal + itemRangeLength);
                    break;
                }
                
                if (selectionRangeLocal >= itemRangeLocal && selectionRangeLocal < (itemRangeLength + itemRangeLocal)) {
                    if ((selectionRangeLength + selectionRangeLocal) < itemEndLocal) {
                        textv.selectedRange = NSMakeRange(itemRangeLocal, itemRangeLength);
                    }
                    else if ((selectionRangeLocal + selectionRangeLength) > itemEndLocal) {
                        textv.selectedRange = NSMakeRange(itemRangeLocal, selectionRangeLocal - itemRangeLocal + selectionRangeLength);
                    } else if ((selectionRangeLocal + selectionRangeLength) == itemEndLocal) {
                        textv.selectedRange = NSMakeRange(itemRangeLocal, itemRangeLength);
                    }
                    break;
                }
                if (selectionRangeLocal == itemRangeLocal && selectionRangeLength < itemEndLocal) {
                    textv.selectedRange = NSMakeRange(itemRangeLocal, itemRangeLength);
                    break;
                }
            } else {
                if (itemEndLocal >= selectionRangeLocal && selectionRangeLocal >= itemRangeLocal) {
                    BOOL startRange = selectionRange.location <= (itemRangeLocal + itemRangeLength / 2.0);
                    
                    textv.selectedRange = NSMakeRange(startRange ? itemRangeLocal : (itemRangeLength + itemRangeLocal), 0);
                    break;
                }
            }
        }
    }