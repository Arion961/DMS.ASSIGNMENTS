RETAIL_CENTER(
    uniqueID: INTEGER PRIMARY KEY,
    type: VARCHAR(50),
    address: VARCHAR(200)
)

SHIPPED_ITEM(
    itemNumber: INTEGER PRIMARY KEY,
    weight: DECIMAL(10,2),
    dimensions: VARCHAR(50),
    insuranceAmount: DECIMAL(10,2),
    destination: VARCHAR(200),
    finalDeliveryDate: DATE,
    retailCenterID: INTEGER NOT NULL,
    FOREIGN KEY (retailCenterID) REFERENCES RETAIL_CENTER(uniqueID)
)

TRANSPORTATION_EVENT(
    scheduleNumber: INTEGER PRIMARY KEY,
    type: VARCHAR(20),
    deliveryRoute: VARCHAR(100)
)

SHIPMENT_TRANSPORT(
    itemNumber: INTEGER,
    scheduleNumber: INTEGER,
    sequence: INTEGER,  -- to indicate order of transport events
    PRIMARY KEY (itemNumber, scheduleNumber),
    FOREIGN KEY (itemNumber) REFERENCES SHIPPED_ITEM(itemNumber),
    FOREIGN KEY (scheduleNumber) REFERENCES TRANSPORTATION_EVENT(scheduleNumber)
)
