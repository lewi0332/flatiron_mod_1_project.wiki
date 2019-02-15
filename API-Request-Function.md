## The Function to pull from the API

We created a single function to collect the total number of entries for a given city and category. This required determining the total before setting the number of loops to run.  Yelp API restricts the results to a maximum of 50. Thus in many cases the function needed to collect more than one pull. 



```
client_id = os.environ.get('YELP_ID')
api_key = os.environ.get('YELP_KEY')

url = 'https://api.yelp.com/v3/businesses/search'
headers = {
        'Authorization': 'Bearer {}'.format(api_key),
    }


def yelp_pull(cat, lat, lon):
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
                      }      
    response = requests.get(url, headers=headers, params=url_params)
    results = response.json()['total']
    
    
    temp_list= []
    rng = math.ceil(results/50)
    print(rng)
    for i in range(0,rng):
        print(offset)
        url_params = {
                     'term': 'restaurants',
                     'limit': 50,
                     'categories': str(cat),
                     'offset': offset,
                     'latitude':lat,
                     'longitude':lon,
                     'radius':40000
                      }
        
        
        response = requests.get(url, headers=headers, params=url_params)
        results = response.json()['total']
        for x in range(len(response.json()['businesses'])):
                 temp_list.append(response.json()['businesses'][x])
        offset +=50
    return temp_list
```


## Pulling data for each city and food type with the above function:

Create a list of each city and the coordinates of it's center (as determined by yelp).

We used the above function and our new city location list to build a pandas DataFrame for each city and type. We then concatenated this data frame to a master list. 


example:
```
sf_stk_list = yelp_pull('steak', start_point['san francisco'][0], start_point['san francisco'][1])
```


## Cleaning the Data

Step 1: Start a master DataFrame to hold all the results:
```
yelp_master_data = pd.DataFrame()
```

Step 2: Create a DataFrame from an list above.
```
chi_df = pd.DataFrame(chi_veg_list)
```

Step 3: Create a column to label the city:
```
chi_df['city']='chicago'
```

Step 4: Add a collumn to the dataframe with the specific food type
```
chi_df['category']='vegan'
```

Step 5: Create a new collumn to convert number of $$ to an integer.
```
chi_df['price']= chi_df['price'].map(lambda x: len(x), na_action='ignore')
```

Step 6: Create a mean of the Price collumn
```
mean = chi_df['price'].mean()
```

Step 7: Add that mean to the rows with missing values
```
chi_df['price'].fillna(mean, inplace=True)
```

Step 8: Convert coordinates into two distinct collumns

```
df2 = chi_df["coordinates"].apply(pd.Series)
chi_df = pd.concat([chi_df, df2], axis = 1)
```

Step 9: drop all the colums we don't need.
```
chi_df.drop(['coordinates''phone','display_phone','alias','distance', 'id', 'image_url', 'is_closed','location', 'transactions','categories', 'url'], axis = 'columns', inplace=True)
```

Step 10: Concat this clean DataFrame to the master DataFrame.
```
master_df = pd.concat([master_df, chi_df])
```

## Combine all 8 steps into one function to clean all 22 lists:

```
yelp_master_data = yelp_clean(yelp_list, type_list, city_list)
```

## Save the Master DataFrame to a csv: 
```
yelp_master_data.to_csv('yelp_master_data.csv')
```