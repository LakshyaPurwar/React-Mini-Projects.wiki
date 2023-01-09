# The Logic of Adding Skeleton Loader

* First  , for the page , replicate the div structure , replacing all the images and other elements with divs.
* Apply some light gray color to the skeleton divs.
* As for cards , using Array(8).fill(<Skeleton />) , we first created a single card skeleton, then using this array concept
 a list of desired no. of skeleton cards was returned from the exported component.
* Now , in the page , the skeleton or the actual object will be rendered conditionally.
* The state variable [isLoading ,setIsLoading ] if true , skeleton is rendered , otherwise actual list.
* In useEffect , api call is made in async function . Initially , isLoading is true. When the data is received and the list is set , isLoading is set as 
 false; 