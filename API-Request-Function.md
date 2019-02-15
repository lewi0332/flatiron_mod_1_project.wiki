### The Function to pull from the API





`def yelp_pull(cat, lat, lon):
    '''explain this:
    INPUTS: 
    OUTPUTS: returns a list of dictionaries for each restaurant 
    '''
    #do an initial request to get the total availble results.
    results = 0
    offset = 0
    url_params = {
                     'term': 'restaurants',
                     'limit': 50,
                     'categories': str(cat),
                     'offset': offset,
                     'latitude':lat,
                     'longitude':lon,
                     'radius':40000
                      }`

### Pulling data for each city and food type:

We used the above function to create a pandas DataFrame for each city and type. We then concatenated this data frame to a master list. 

`sf_stk_list = yelp_pull('steak', start_point['san francisco'][0], start_point['san francisco'][1])`