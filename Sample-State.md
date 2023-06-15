```js

{
   entities: {
     users: {
        1: {
            id: 1,
            name: "Paulo P",
            email: "pauloP@gmail.com",
        },
        2: {
            id: 2,
            name: "Chris C",
            email: "ChrisC@gamil.com",
        },
        3: {
            id: 3,
            name: "Mike M",
            email: "MikeM@yahoo.com",
        }
    },
    products: {
        1: {
            id: 1,
            name: "Wind Breaker Jacket",
            category: 'Mens',
            size_fit: 'L',
            description: 
                [
                    "4-way stretch with DWR finish", 
                    "soft and warm",
                    "Bonded zippers", 
                    "Side hand pockets, zippered front pockets, zippered chest pocket"
                ],
            description: "This should be no more than 300 characters long",
            price: 95.00,
            style_code: '13412dd112' 
        },
        2: {
            id: 2,
            name: "Turtle Shell Jacket",
            category: 'Womens',
            size_fit: 'S',
            description: 
                [
                    "30+ UPF rating", 
                    "Front hand pockets (one zippered)",
                    "Bonded zippers", 
                    "PackFast™ Packing Band"
                ],
            description: "This should be no more than 300 characters long",
            price: 45.00,
            style_code: '13412cccs12' 
        },
        3: {
            id: 3,
            name: "SUN HAT",
            category: 'Accessory',
            size_fit: 'Universal',
            description: 
                [
                    "Lightweight", 
                    "Unstructured 3-panel with 2.75 brim",
                    "Removable paracord chin strap with cord lock", 
                    "Bungee adjustment with cord lock at headband
"
                ],
            description: "This should be no more than 300 characters long",
            price: 35.00,
            style_code: '13412d3ZAQQ' 
        },
    },
    cartItems: {
        1: {
            quantity: 3,
            productId: 1,
            userId: 1,
        },
        2: {
            quantity: 1,
            productId: 2,
            userId: 2,
        },
        3: {
            quantity: 5,
            productId: 1,
            userId: 3,
        },
    },
    reviews: {
        1: {
            userId: 1,
            productId: 2,
            rating: 5,
            body: "Great Item, I would give it a 10 if I could",
        },
        2: {
            userId: 2,
            productId: 6,
            rating: 1,
            body: "Item broke after single use, wouldn't recommend"
        },
        3: {
            userId: 5,
            productId: 10,
            rating: 2,
            body: "Nothing great, nothing bad",
        },
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect credentials"],
        signup: ["Please try again, invalid email/password"],
        reviewSubmit: ["Please enter a valid review"]
    },
    session: { currentUserId: 7 }
   }

```