#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int Number_Of_Courses;

    cout << "Enter number of courses taken this semester: ";
    cin >> Number_Of_Courses;

    if (Number_Of_Courses <= 0) {
        cout << "Invalid number of courses.\n";
        return 0;
    }

    double Grade[100];    // grade point of each course (e.g. 4.0, 3.33)
    double Credit[100];  

    double Total_Credits = 0.0;
    double Total_GradePoints = 0.0;   // sum of (grade * credit)

    for (int i = 0; i < Number_Of_Courses; i++) {
        cout << "Course " << (i + 1) << endl;

        cout << "Enter Grade Point (0.0 to 4.0): ";
        cin >> Grade[i];

        cout << "Enter Credit Hours: ";
        cin >> Credit[i];

        Total_GradePoints += Grade[i] * Credit[i];
        Total_Credits += Credit[i];
    }

    double Semester_GPA = Total_GradePoints / Total_Credits;

    char Has_Previous;
    double Previous_CGPA = 0.0, Previous_Credits = 0.0, Previous_GradePoints = 0.0;

    cout << "Do you have previous Semester records? (y/n): ";
    cin >> Has_Previous;

    if (Has_Previous == 'y' || Has_Previous == 'Y') {
        cout << "Enter previous CGPA: ";
        cin >> Previous_CGPA;
        cout << "Enter previous total credit hours: ";
        cin >> Previous_Credits;

        Previous_GradePoints = Previous_CGPA * Previous_Credits;
    }

    double CGPA = (Total_GradePoints + Previous_GradePoints)
                / (Total_Credits + Previous_Credits);

    cout << fixed << setprecision(2);
    cout << "\n---------- Result ----------\n";
    for (int i = 0; i < Number_Of_Courses; i++) {
        cout << "Course " << (i + 1)
             << " -> Grade: " << Grade[i]
             << ", Credit Hours: " << Credit[i] << "\n";
    }
    cout << "\nTotal credit hours (this semester): " << Total_Credits << "\n";
    cout << "Total grade points (this semester): " << Total_GradePoints << "\n";
    cout << "Semester GPA: " << Semester_GPA << "\n";
    cout << "Overall CGPA: " << CGPA << "\n";
    
    
    return 0;
}
