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
