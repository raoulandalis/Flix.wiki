store = {

    session: {
        user: {
            id,
            username,
            first_name,
            last_name,
            email
        }
    },

    posts: {
        1: {
            id,
            name,
            description,
            genre,
            post_image,
            created_at,
            user: {
                id,
                first_name,
                last_name,
                email
            }
        },

        2: {
            id,
            name,
            description,
            genre,
            post_image,
            created_at,
            user: {
                id,
                first_name,
                last_name,
                email
            }
        },
    },

    reviews: {
        1: {
            id,
            content,
            rating,
            post_id,
            user_id,
            created_at
        },

        2: {
            id,
            content,
            rating,
            post_id,
            user_id,
            created_at
        }
    }
}
