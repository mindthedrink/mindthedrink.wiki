Ingredients with its classification to be used in generic cocktails (ie: non brand-specific)

1. Seasoning (salt, herbs, or spices added to the cocktail to enhance the flavour)
2. Garnish (a small amount of food used to decorate the cocktail)
3. Ingredient (main liquid ingredients) in [Seed File]


```ruby

ingredients = {
    'Fermented' => {
        'Beer' => {},
        'Cider' => {
            'Sidra Natural' => {},
        },
        'Wine' => {
            'Red Wine' => {},
            'White Wine' => {
                'Dry White Wine' => {},
            },
            'Pink Wine' => {},
            'Sparkling Wine' => {
                'Champagne' => {},
                'Prosecco' => {},
                'Cava' => {},
            },
        },
    },
    'Fortified Wine' => {
        'Lillet' => {},
        'Port' => {
            'Red Port' => {},
        },
        'Sherry / Jeréz' => {
            'Fino' => {},
        },
        'Madeira' => {},
        'Marsala' => {},
        'Comandaria Wine' => {},
        'Vermouth' => {
            'Red Vermouth' => {},
            'Dry Vermouth' => {},
            'Sweet Vermouth' => {},
            'White Vermouth' => {},
            'Amber Vermouth' => {},
            'Rose Vermouth' => {},
        },
    },
    'Bitter' => {
        'Alcoholic Bitters' => {
            'Angostura' => {},
            'Amaro' => {},
            'Aperol' => {},
            'Campari' => {},
            "Peychaud's Bitters" => {},
            "Fernet Branca" => {},
            "Jägermeister" => {},
            "Orange Bitters" => {},
            "Peach Bitters" => {},
        },
        'Non-Alcoholic Bitters' => {},
    },
    'Liquor or Spirit' => {
        'Brandy' => {
            'Cognac' => {},
            'Brandy de Jerez' => {},
            'Pisco' => {},
            'Grape Brandy' => {},
            'Apricot Brandy' => {},
            'Kirsch' => {},
            'Apple Brandy' => {
                'Calvados' => {},
            },
            'Peach Schnapps' => {},
            'Pomace Brandy or Marc' => {
                'Aguardiente' => {},
                'Orujo' => {},
                'Grappa' => {},
            },
        },
        'Gin' => {
            'London Gin' => {},
            'Old Tom Gin' => {},
        },
        'Jenever' => {},
        'Rum' => {
            'Dark Rum' => {},
            'White/Silver Rum' => {},
            'Gold Rum' => {},
            'Añejo Rum' => {},
        },
        'Cachaca' => {
            'White/Silver Cachaca' => {},
            'Gold Cachaca' => {},
        },
        'Tequila' => {
            'Silver Tequila' => {},
            'Tequila Reposado' => {},
        },
        'Vodka' => {},
        'Whisky' => {
            'Malt Whisky' => {
                'Single Malt Whisky' => {},
                'Blended Malt Whisky' => {},
            },
            'Scotch Whisky' => {
                'Single Malt Scotch Whisky' => {},
                'Blended Malt Scotch Whisky' => {},
            },
            'Smoked Whisky' => {
                'Irish Smoked Whisky' => {},
                'Scotch Smoked Whisky' => {},
            },
            'Irish Whiskey' => {},
            'Blended Whisky' => {},
            'Grain Whiskey' => {
                'Bourbon Whiskey' => {
                    'Tennessee Whiskey' => {},
                },
                'Rye Whiskey' => {},
            },
            'Wheat Whiskey' => {},
        },
    },
    'Flavored Liquor' => {
        'Absinthe' => {},
        'Akvavit' => {},
        'Flavored Gin' => {},
        'Flavored Rum' => {
            'Lemon Rum' => {},
            'Lime Rum' => {},
            'Orange Rum' => {},
            'Vanilla Rum' => {},
            'Raspberry Rum' => {},
            'Mango Rum' => {},
            'Coconut Rum' => {},
            'Pineapple Rum' => {},
            'Banana Rum' => {},
            'Passion fruit Rum' => {},
            'Watermelon Rum' => {},
        },
        'Flavored Tequila' => {
            'Lime Tequila' => {},
            'Orange Tequila' => {},
            'Mango Tequila' => {},
            'Coconut Tequila' => {},
            'Watermelon Tequila' => {},
            'Strawberry Tequila' => {},
            'Pomegranate Tequila' => {},
            'Chili pepper Tequila' => {},
            'Jalapeño Tequila' => {},
            'Cocoa Tequila' => {},
            'Coffee Tequila' => {},
        },
        'Flavored Vodka' => {

            'Lemon Vodka' => {},
            'Lime Vodka' => {},
            'Lemon-lime Vodka' => {},
            'Orange Vodka' => {},
            'Tangerine Vodka' => {},
            'Grapefruit Vodka' => {},
            'Raspberry Vodka' => {},
            'Strawberry Vodka' => {},
            'Blueberry Vodka' => {},
            'Vanilla Vodka' => {},
            'Black currant Vodka' => {},
            'Chili pepper Vodka' => {},
            'Cherry Vodka' => {},
            'Apple Vodka' => {},
            'Green apple Vodka' => {},
            'Cinnamon Vodka' => {},
            'Coffee Vodka' => {},
            'Chocolate Vodka' => {},
            'Cranberry Vodka' => {},
            'Peach Vodka' => {},
            'Pear Vodka' => {},
            'Passion fruit Vodka' => {},
            'Pomegranate Vodka' => {},
            'Plum Vodka' => {},
            'Mango Vodka' => {},
            'White grape Vodka' => {},
            'Banana Vodka' => {},
            'Pineapple Vodka' => {},
            'Coconut Vodka' => {},
            'Mint Vodka' => {},
            'Melon Vodka' => {},
            'Rose Vodka' => {},
            'Buffalo grass Vodka' => {},
            'Açaí Vodka' => {},
            'Herbs (kryddat brännvin) Vodka' => {},
            'Bacon Vodka' => {},
            'Honey Vodka' => {},
            'Kiwifruit Vodka' => {},
            'Feijoa Vodka' => {},
            'Whipped cream Vodka' => {},
            'Tea Vodka' => {},
        },
    },
    'Liqueur or Cordial' => {
        'Berry Liqueur' => {
            'Blackberry Liqueur' => {},
            'Blackcurrant Liqueur' => {
                'Crème de Cassis' => {},
            },
            'Cherry Liqueur' => {},
            'Raspberry Liqueur' => {},
        },
        'Chocolate Liqueur' => {
            'Créme De Cacao' => {
                'Créme De Cacao (Brown)' => {},
                'Créme De Cacao (White)' => {},
            },
        },
        'Coffee Liqueur' => {
            'Kahlua' => {},
        },
        'Cream Liqueur' => {
            'Ponche' => {},
        },
        'Marc Liqueur' => {
            'Crema de Orujo' => {},
        },
        'Ron Miel / Honey Rum' => {},
        'Flower Liqueur' => {},
        'Orange Liqueur' => {
            'Blue Curaçao' => {},
            'Triple Sec' => {
                'Cointreau' => {},
            },
            'X-Rated Fusion' => {},
            'Grand Marnier' => {},
        },
        'Peach Liqueur' => {},
        'Sloe Liqueur' => {
            'Patxaran' => {},
        },
        'Herbal Liqueur' => {
            'DOM Bénédictine' => {},
            'Drambuie' => {},
            'Galliano ' => {},
        },
        'Maraschino' => {},
        'Limoncello' => {},
        'Anise-flavored Liqueur' => {
            'Arak' => {},
            'Anisette' => {},
            'Pastis' => {},
            'Raki' => {},
            'Alaki' => {},
            'Sambuca' => {},
            'Ouzo' => {
                'Tsipouro' => {},
            },
        },
        'Honey Liqueur' => {},
        'Almond Liqueur' => {
            'Amaretto' => {
                'Disaronno' => {},
            },
        },
        'Whisky Liqueur' => {
            'Irish Cream' => {},
        },
        'Crème de Menthe' => {
            'Crème de Menthe (Green)' => {},
            'Crème de Menthe (White)' => {},
        },
    },

    'Mixer or Sweetener' => {
        'Water' => {
            'Still Water' => {},
            'Sparkling Water' => {},
        },
        'Fruit Juice' => {
            'Coconut Milk' => {},
            'Orange Juice' => {},
            'Lime Juice' => {},
            'Lemon Juice' => {},
            'Tomato Juice' => {},
            'Pear Juice' => {},
            'Peach Juice' => {},
            'Pineapple Juice' => {},
            'Cranberry Juice' => {},
            'Grapefruit Juice' => {},
            'Olive Juice' => {},
            'Apple Juice' => {},
            'Mandarin Juice' => {},
            'Strawberry Juice' => {},
            'Pomegranate Juice' => {},
        },
        'Soda' => {
            'Soda Water' => {},
            'Cola' => {},
            'Orange Soda' => {},
            'Lemon Soda' => {},
            'Lemon-lime Soda' => {},
        },
        'Tonic Water' => {},
        'Cream' => {},
        'Milk' => {},
        'Half and Half' => {},
        'Sugar' => {
            'Brown Sugar' => {},
            'White Sugar' => {},
            'Powdered Sugar' => {},
        },
        'Syrup' => {
            'Agave Nectar' => {},
            'Grenadine' => {},
            'Honey' => {
                'Clear Honey' => {},
            },
            'Simple Syrup' => {},
            'Currant Syrup' => {},
            'Gomme Syrup' => {},
            'Orgeat Syrup' => {},
            'Raspberry Syrup' => {},
            'Strawberry Syrup' => {},
            'Sugar Syrup' => {},
            'Lime Syrup' => {},
            'Blackberry Syrup' => {},
            'Vanilla Extract' => {},
        },
        'Brewed Beverage' => {
            'Coffee' => {
                'Espresso' => {},
            },
            'Tea' => {},
        },
        'Egg' => {
            'Egg White' => {},
            'Egg Yolk' => {},
        },
        'Ginger Ale' => {},
        'Ginger Beer' => {},
        'Orange Flower Water' => {},
        'Fruit Puree' => {
            'Peach Puree' => {},
        },
    },
    'Seasoning' => {
        'Herbs' => {
            'Mint Leaf' => {},
        },
        'Salt' => {},
        'Celery Salt' => {},
        'Fruit' => {
            'Lime Wedge' => {},
        },
        'Pepper' => {},
        'Vegetables' => {
            'Onion Slice' => {},
            'Red Hot Chili Peppers Slice' => {}
        },
        'Sauces' => {
            'Tabasco' => {},
            'Worcestershire Sauce' => {},
        },
    },
}
```