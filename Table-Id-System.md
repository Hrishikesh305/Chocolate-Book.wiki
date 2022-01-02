Each cell in each table has its "co-ordinates" written together as it's Id. in this case, the x-co-ordinate is the short form of the data type its column is handling, and its y-co-ordinate is its cardinal order [note the first cell in a column has its order as "0"\
> It the program, the data short form is called the "idSkeleton"


`idSkeletons = ["id", "name", "adrs", "order", "stat", "date", "pay"]`: this is the list of Id skeletons of the orders table. If you look at the non-numerical part of any cells id from this table, you will be easily able to say which column it is from. [The idSkeletons of other tables can be found in the function focusOnNext(currentId) in inputManager.js] Now, add a numeric number [Which represents the row, such that the first row is 0, and the last being `numberOfRows`(a global variable)-1.

For example the first id cell will have its Id as `id0` and the first name cell will have its id as `name0` and so on.
