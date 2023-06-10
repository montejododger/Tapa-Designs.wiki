```js

entities: {
    users: {
        1: {
            id: 1,
            name: "Billy Phan",
            email: "billy.phan4@gamil.com",
        },
        2: {
            id: 2,
            name: "Bob Dole",
            email: "BobDole714@gamil.com",
        },
        3: {
            id: 3,
            name: "John Doe",
            email: "mysteryman@yahoo.com",
        },
    },
    categories: {
        1: {
            id: 1,
            name: 'Home and Furniture',
        },
        2: {
            id:2,
            name: 'Snacks and Grocery',
        },
        3: {
            id:3,
            name: 'Toys'
        }
    },
    products: {
        1: {
            id: 1,
            title: "Fidget Activity Mat",
            bulllet: 
                [
                    "designed to give better mobility", 
                    "soft and warm",
                    "unique design", 
                    "perfect gift idea for people with dementia", 
                    "bright colors and several activity"
                ],
            description: "This should be no more than 300 characters long",
            price: 45.00,
            quantity: 50 
        },
        2: {
            id: 2,
            title: "Pour Over Coffee Filter Steel",
            bulllet: 
                [
                    "Made out of stainless steel", 
                    "No filter paper needed",
                ],
            description: "Enjoy a good cup of coffee that is environment friendly",
            price: 13.99,
            quantity: 12 
        },
        3: {
            id: 3,
            title: "Sora from Kingdom Hearts Action Figure",
            bulllet: 
                [
                    "Comes with the keyblade", 
                    "Not suitable for children under 3",
                    "1 year warranty", 
                    "Other accessories not included",
                    "Collectors item"
                ],
            description: "People say he is overpowered in Super Smash Bros",
            price: 64.99,
            quantity: 2 
        },
    },
    cartItems: {
        1: {
            quantity: 3,
            productId: 1,
            userId: 1,
        },
        2: {
            quantity: 12,
            productId: 2,
            userId: 2,
        },
        3: {
            quantity: 2,
            productId: 1,
            userId: 3,
        },
    },
    reviews: {
        1: {
            userId: 1,
            productId: 2,
            rating: 4.5,
            comment: "This is the best item I've sever used.  I would give it a 10 if I could",
        },
        2: {
            userId: 2,
            productId: 6,
            rating: 3,
            comment: "Product did its job, but it was a bit on the pricier side"
        },
        3: {
            userId: 5,
            productId: 10,
            rating: 1.3,
            comment: "This product broke after 1 use.  I would not recommend this product to anyone",
        },
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect credentials"],
        reviewSubmit: ["Please enter a valid review"],
        signup: ["Please try again, invalid username/password"]
    },
    session: { 
        currentUser: 1
    }
}
```