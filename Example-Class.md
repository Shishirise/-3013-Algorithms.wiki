1. Class with int and string for Date
```cpp
class Date {
private:
    int day;
    string month;

public:
    Date(int d, string m) { day = d; month = m; } // Constructor
    void display();
};
```

2. Class for Linked List Node with Date
```cpp
class Date {
public:
    int day;
    int month;
    int year;
    
    Date(int d, int m, int y) : day(d), month(m), year(y) {}
};

class Node {
public:
    Date* date;
    Node* next;

    Node(Date* d) : date(d), next(nullptr) {}
};
```
3. Class with Pointer for Date (Dynamic Allocation)
```cpp
class Date {
private:
    Date* date;

public:
    Date(int d, string m) {
     date = new Date(d, m);  // Dynamic allocation
    }

    ~Date() { delete date; } // Destructor
};
```
4. Class with Function for Date
```cpp
class Date {
public:
    int day;
    int month;
    int year;

    // Constructor to initialize the Date object
    Date(int d, int m, int y);

    // Function to add days to the current date and return a boolean for success/failure
    bool addDays(int days);
};
