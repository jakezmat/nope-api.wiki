**_INTERMEDIATE_ Nope (Yelp Clone) Store Shape:**

```
store = {

    session: {},
    businesses: {

        allBusinesses: {
            [businessId]: {
                businessData,
                businessTags: [tagData]
            },
        optionalOrderedList: [],
        },

        singleBusiness: {
            businessData,
            BusinessImages: [imagesData],
            Owner: {
                ownerData
            },
            businessTags: [tagData]
        },
    },

    reviews: {
        business: {
            [reviewId]: {
                reviewData,
                User: {
                    userData,
                },
                ReviewImages: [imagesData],
            },
            optionalOrderedList: [],
        },

        user: {
            [reviewId]: {
                reviewData,
                User: {
                    userData
                },
                Business: {
                    businessData
                },
                ReviewImages: [imagesData]
            },
            optionalOrderedList: []
        },
    },
}
```