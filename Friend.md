# Friend Keyword:
Friend is a keyword that is utilized for giving access to a class or function that might need some of the private or protected members of a class. It is often debated on whether or not this breaks encapsulation by allowing these classes or functions to access the private methods. 
## Example Code:
1. //Friending ostream to print out integers a certain way
2. friend ostream& os <<(ostream& os, int& val) {
3. cout << "[" << val << "]";
4. }