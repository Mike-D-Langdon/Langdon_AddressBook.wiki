# Section A:  Description
* ### A.1) State of System:  
It works for the most part.  There is a problem with the file reading that started happening after I changed something, in which the first entry in the file is no longer read in.  It used to work, but now it doesn't.  I will put screen shots in the doc in Section D.  The search finds all values given a partial search term, although it finds all items greater than or equal to the search term.  The add and remove methods work as they should.  The list method lists everything in alphabetical order by last name.  When searching for an entry not in the list, an error occurs.
* ### A.2) List of Classes:  
The three classes, besides the main class and the test classes, are AddressEntry, Menu, and AddressBook.  Menu is a static class and AddressEntry is just a collection of fields.  The only class with a data structure worth mentioning is AddressBook.  I used a TreeMap to store the AddressEntry objects because it has a quick find capability and stores keys in sorted order.  It is based on a red-black tree, which has a get/find order of O(log n).  In terms of space, it is O(n).
# Section B:  
### JavaDoc URL:  [http://csweb01.csueastbay.edu/~gc9549](http://csweb01.csueastbay.edu/~gc9549)
# Section C: 
### UML/Design:
* ### UML Class Hierarchy Design:  [UML Diagram](https://lucid.app/documents/view/60faa489-1059-4027-83db-c8f5f9493328)
# Section D:  
### Working Screenshots:  [Working Screenshots and Commit History doc](https://docs.google.com/document/d/e/2PACX-1vSNPcvKCXco5x---1cVgWfpIDA89MawwsWtYdTFdgpeuln-r3su5hj2_S4q-heY9A/pub)
* ### D.1) Work Instance 1:  
Read in entries from a database (using a file for now), followed by a listing.  Screenshots:
* ### D.2) Work Instance 2:  
Immediately following D1 add an entry and list.  Screenshots:
* ### D.3) Work Instance 3:  
Immediately following D2 remove and entry and list.  Screenshots:
* ### D.4) Work Instance 4:  
Immediately following D3 do a find that retrieves at least one entry.  Then a find that retrieves none.  Screenshots:
# Section E:  
### Commit History:  
Screenshots and code tree:  See the doc linked in Section D.
# Section F:  
### Demonstrate Project:  YouTube link [YouTube demonstration](https://youtu.be/zv7ZoNpR_m4)




