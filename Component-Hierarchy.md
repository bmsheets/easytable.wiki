# Component Hierarchy

## General
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * `SessionFormContainer`

## MainPage
* `MainPage`
  * `RestaurantSearchContainer`
  * `RestaurantIndexContainer`
  * `RestaurantShowContainer`
  * `ReviewIndexContainer`

## Footer
* (No sub components, various links)

## Session
* `SessionFormContainer` and `SessionForm`
    * Route: `/#/login`, `/#/signup `
    * State: `errors.login`

## Restaurants
* `RestaurantShowContainer and RestaurantShow`
* `RestaurantSearch` and `RestaurantSearchContainer`
* `RestaurantIndexContainer` and `RestaurantIndex`
  * `RestaurantIndexItem`

## Reservations
* `ReservationFormContainer` and `ReservationForm`
    * ReservationForm

## Reviews
* `ReviewFormContainer` and `ReviewForm`
* `ReviewIndexContainer` and `ReviewIndex`
  * `ReviewIndexItem`

## Favorites
* `FavoriteFormContainer` and `FavoriteForm`




