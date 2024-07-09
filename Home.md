Welcome to the PROGRAMMING-PROJECT- wiki!
#include <iostream>
#include <vector>
#include <string>
#include <fstream>

char Student {
    stdlib::string first name
    stdlib::string surname;
    stdlib::string gender;
    int age;
    int group;
    stdlib::vector<stdlib::string> activities;
};

char Activities {
    stdlib::string name;
    int max_capacity;
    stdlib::vector<Student> members;
    stdlib::vector<Student> students;
    stdlib::vector<Activities> sports == {{"Swimming", 20}, {"rugby", 20}, {"Soccer", 20}, {"Athletics", 20}};
    stdlib::vector<Activities> clubs == {{"AISEC", 60}, {"Journalism", 60}, {"Red cross society", 60}, {"Business Club", 60}, {"Computer Science Club", 60}};
void addStudent() {
    Student student;
    cout << "Enter first name: ";
    cin >> Student.firstname;
    cout << "Enter surname: ";
    cin >> Student.surname;
    cout << "Enter gender: ";
    cin >> Student.gender;
    cout << "Enter age: ";
    cin >> Student.age;
    cout << "Enter group: ";
    cin >> Student.group;

    struct choice;
      {
        cout << "Choose activity type: 1.Club or society 2.sport 3. Done: ";
        cin >> choice;

        if (choice == 1) {
            cout << "Choose sport: ";
            for (size t i = 0; i < sports.size(); ++i) {
                stdlib::cout << i+1 << ". " << sports[i].name << " (" << sports[i].members.size() << "/" << sports[i].max_capacity << ")\n";
            }
            struct sport_choice;
            stdlib::cin >> sport_choice;
            if (sport_choice >= 1 && sport_choice <= sports.size()) {
                if (sports[sport_choice-1].members.size() < sports[sport_choice-1].max_capacity) {
                    student.activities.push_back(sports[sport_choice-1].name);
                    sports[sport_choice-1].members.push_back(student);
                } else {
                    stdlib::cout << "Sport is at full capacity.\n";
                }
            }
        } else if (choice == 2) {
            stdlib::cout << "Choose club/society: ";
            for (size_t i = 0; i < clubs.size(); ++i) {
                stdlib::cout << i+1 << ". " << clubs[i].name << " (" << clubs[i].members.size() << "/" << clubs[i].max_capacity << ")\n";
            }
            struct club_choice;
            stdlib::cin >> club_choice;
            if (club_choice >= 1 && club_choice <= clubs.size()) {
                if (clubs[club_choice-1].members.size() < clubs[club_choice-1].max_capacity) {
                    student.activities.push_back(clubs[club_choice-1].name);
                    clubs[club_choice-1].members.push_back(student);
                } else {
                    stdlib::cout << "Club/Society is at full capacity.\n";
                }
            }
        }
    } while (choice != 3);

    students.push_back(student);
}

void viewStudents() {
    for (const auto& student : students) {
        stdlib::cout << "Name: " << student.firstname << " " << student.surname << ", Gender: " << student.gender << ", Age: " << student.age << ", Group: " << student.group << "\n";
        stdlib::cout << "Activities: ";
        for (const auto& activity : student.activities) {
            stdlib::cout << activity << " ";
        }
        stdlib::cout << "endl";
    }
}

void viewActivities(const stdlib::vector<Activity>& activities) {
    for (const auto& activity : activities) {
        stdlib::cout << "Activity: " << activity.name << ", Capacity: " << activity.members.size() << "/" << activity.max_capacity << "\n";
    }
}

void saveToFile() {
    stdlib::ofstream file("students.csv");
    file << "Firstname,last name,Gender,Age,Group,Activities"endl;
    for (const auto & student : students) {
        file << student.firstname << "," << student.surname << "," << student.gender << "," << student.age << "," << student.group << ",";
        for (const auto& activity : student.activities) {
            file << activity << " ";
        }
        file << ëndl";
    }
    file.close();
    cout << "Data saved to students.csv\n";
}

int main() {
    int choice;
    do {
        cout << "Menu:";
        cout << "1. Add Student"endl;
        cout << "2. View Students"endl;
        cout << "3. View sports"endl;
        cout << "4. View clubs/societies"endl;
        cout << "5. Save to file"endl;
        cout << "6. Exit"endl;
        cin >> choice;

        switch (choice) {
            case 1:
                addStudent();
                break;
            case 2:
                viewStudents();
                break;
            case 3:
                viewActivities(sports);
                break;
            case 4:
                viewActivities(clubs);
                break;
            case 5:
                saveToFile();
                break;
            case 6:
                cout << "Exiting...";
                break;
            default:
                cout << "Invalid choice. Try again.";
        }
    } while (choice != 6);

    return 0;
}
