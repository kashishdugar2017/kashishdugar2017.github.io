---
layout: post
title: "Bonus - My Life as a Module Tree"
date: 2026-12-07
---

I was bored after my session, so I made a Rust library about my whole life. The crate is called `kashish`. It has modules for sports, study, hobbies, family, dreams and friends, two enums, and a struct for my personality and favourites. I typed all of it myself.

My favourite restaurant and my friends' names are swapped for "secret", because this blog is public.

```rust
struct PersnalotiesAndFavs {
    age: u32,
    fav_food: String,
    fav_color: String,
    fav_book: String,
    qualities: String,
    dream_job: String,
    fav_reastraunt: String,
    fav_place: String,
}

mod sports {
    mod swim {
        fn free() {}
        fn back() {}
        fn brst() {}
        fn fly() {}
    }
    mod gymnastics {
        fn bars() {}
        fn beam() {}
        fn floor() {}
        fn vault() {}
    }
    mod sports_i_have_tried {
        fn climbing() {}
        fn running() {}
        fn skateboarding() {}
        fn inline_skating() {}
        fn football() {}
        fn pickleball() {}
        fn batmintin() {}
    }
}

mod study {
    mod coding {
        fn rust() {}
        fn python() {}
        fn moonlight() {}
        fn petzold() {}
        fn blog() {}
    }
    mod math {
        fn aops() {}
        fn kumon_math() {}
    }
    mod english {
        fn kumon_english() {}
        fn reading() {}
    }
}

mod hobbies {
    fn cooking() {}
    fn diy() {}
    fn watching_tv() {}
    fn playing_on_jungle_gym() {}
}

mod family {
    enum Family {
        Mumma,
        Papa,
        Maitreyi,
        Agastya,
    }
}

mod dreams {
    fn make_my_own_swimming_pool() {}
    fn go_to_olimpics() {}
    fn make_my_own_company() {}
    fn have_a_big_house_with_storage_and_laundry_room() {}
}

mod freinds {
    enum Freinds {
        Secret1,
        Secret2,
        Secret3,
        Secret4,
        Secret5,
        Secret6
    }
}

mod fav {
    use super::PersnalotiesAndFavs;
    fn fav() {
        let favs = PersnalotiesAndFavs {
            age: 9,
            fav_food: String::from("sushi"),
            fav_color: String::from("purple and blue"),
            fav_book: String::from("The troubemakers"),
            qualities: String::from("Honest, Sharp-eyed, Creative, Independent, fixer, Curious, Fadt"),
            dream_job: String::from("start a company"),
            fav_reastraunt: String::from("secret"),
            fav_place: String::from("bankok"),
        };
    }
}
```

## What Rust Said
`cargo build` worked: 0 errors and 37 warnings. Almost all of them say "never used", because nothing is `pub` and nothing is called.

## What I Learned
- A struct has no `=` after its name, and neither does filling one in.
- Modules don't have `()`. Only functions do.
- Filling a struct has to be inside a function, with `let`.
- `super` means "go up to the parent". My struct is at the top, so inside `fav` I needed `use super::PersnalotiesAndFavs;`.
- Rust said my struct was "never constructed", even though I made it! That's because the function `fav` is never called, so everything inside it counts as dead too.

## What I Liked
Everything
