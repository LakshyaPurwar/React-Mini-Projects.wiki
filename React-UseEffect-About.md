# React Use Effect key points : 

### Use : The Effect Hook lets you perform side effects in function components:

useEffect( ()=>{
},[])

1.Run side effects , when the component is first rendered.

2.Then , accompany side effects with every rerender or when a state variable changes

3.Dependency List passed as the second parameter:
a.If no list is passed  ,then the useEffect will run with every rerender
b.If an empty list is passed  , then the useEffect will run only at the first render
c.Otherwise , the variables ( maybe state variables ) , which should trigger the side effect on change should be passed in as a dependency.

4.The dependency passed may be primitive ( Numbers , Strings and Boolean ) or Non-primitive , ( Arrays and Javascript objects).

5.With a rerender , if a primitive dependency is set again to the same value at a rerender , then the useEffect will not run again , as with === the primitive value comes out to be the same.

6.But , if a non primitive value is present as a dependency , then special care should be taken , as  , after rerender , even if the values contained within the non primitive type remains the same , on comparison ===  , there references are different , so  , useEffect my run again.

7.To prevent this, useMemo can be used

Const user = useMemo(()=>{} , [])

Usememo is simple
First it has a callback function that should return the value that you want to be remembered.Maybe some calculation goes into calculating that value in here.

This memoized value will not be recreated with a different reference if the content inside it remains the same .

A dependency list mentioned makes sure that the reference variable is recreated if any of the dependencies change.


8.So , using this memoised value in the dependency list of useEffect will make sure that the useEffect is run only when actual values changes.

9.Next concept is cleanup function , a function returned in the useEffect is called a clean up function. Then clean up function is called before the next useEffect is called , to cancel out the functionality or calls of the previous useEffect.

10.Eg : Removing event listeners , cancelling previous interval count starts by simply using a boolean variable as controller , which when true carries out functionality , and in the useEffect , it is set to false.

Or , there may be API calls on some link click , and when another link click is done , the previous call can be cancelled using AbortCall signal.
Everything will be uploaded to github or pasted here for reference.
