``` python


@chat.Intent()
class BookCar:
    PickUpCity = Slot(
        chat.slots.AMAZON_US_CITY,
        'In what city do you need to rent a car?', 
    )



```
