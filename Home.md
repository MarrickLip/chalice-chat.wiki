``` python


@chat.Intent()
class BookCar:
    PickUpCity = Slot(
        'In what city do you need to rent a car?',
        chat.slots.AMAZON_US_CITY,
    )



```
