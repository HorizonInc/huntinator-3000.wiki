The URL to call is `https://maps.googleapis.com/maps/api/place/nearbysearch/json?parameters`. The parameters are `key` - The google maps API key, `location` - This is formatted as `latitude,longitude` and `radius` - the search radius of places. These are separated as usual by the `&` character.

The returned results will be paginated so in the returned JSON object there will be a `next_page_token` in order to get the next page of results you will need to append this to your next request's parameters as `pagetoken` - keep doing this until you have enough results or there are no more `next_page_token`'s.

The data we want from the response is the `location` object - `response.results[position_in_array].geometry.location` 
and the `name` - `response.results[position_in_array].name`

This call will be completed every time a new hunt is generated.