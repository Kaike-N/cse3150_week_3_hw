# cse3150_week_3_hw

Pointers: I used char* arrays for student names and pointer dereferencing in updateGPA() to change a GPA. Allocated memory for names with new char[] and released it with delete[].

Const: Marked paramters as const to prevent unintended modifactions and treated the GPA array as read-only in averageGPA().

References: Passed int& suze ubti addStudent() so the function could update the student count directly without returning a value.

Casting: Applied static_cast<int> to convert the average GPA from double to int for display and used std::stoi to convert command-line input into an integer.

Exceptions: Threw string messages like "List full" for error cases and caught them with catch(const char* msg) to display clear error output.

Control flow: Implemented the menu logic which used cases and was supported by if/else check for input validation and error handling.
