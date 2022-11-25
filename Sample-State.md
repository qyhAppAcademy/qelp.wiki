```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "monicageller@friends.com",
                firstName: "Monica",
                lastName: "Geller",
                reviewIds: [1]
            },
            2: {
                id: 2,
                email: "chandlerbing@friends.com",
                firstName: "Chandler",
                lastName: "Bing",
                reviewIds: [2]
            }
        },
        businesses: {
            1: {
                id: 1,
                name: "The Smith",
                address: "956 2nd Ave",
                city: "New York",
                state: "NY",
                zipcode: "10022",
                lat: 40.75690682113099,
                lng: -73.9681106011966,
                open: "08:00:00",
                close: "23:00:00",
                category: "Restaurants",
                price: "$$",
                phoneNumber: "(212) 644-2700",
                website: "http://thesmithrestaurant.com",
                reviewIds: [1, 2],
                imageIds: [1]
            }
        },
        reviews: {
            1: {
                id: 1,
                businessId: 1,
                userId: 1,
                rating: 5,
                body: "I love here!",
                imageIds: [2]
            },
            2: {
                id: 2,
                businessId: 1,
                userId: 2,
                rating: 3,
                body: "I wish I love here as much as Monica!",
                imageIds: []
            }
        },
        images: {
            1: {
                id: 1,
                imageableId: 1,
                imageableType: "Business",
                url: "/images/businesses/the_smith.jpg"
            },
            2: {
                id: 2,
                imageableId: 1,
                imageableType: "Review",
                url: "/images/reviews/monica_geller_on_the_smith.jpg"
            }
        },
        ui: {
            loading: true/false,
            modal: true/false
        },
        errors: {
            login: ["Incorrect email/password"],
            review: ["Rating can't be blank", "Body can't be blank"] 
        },
        session: { 
            currentUserId: 1 
        }
    }
}
```