#include <iostream>
#include <fstream>
#include <vector>
#include <queue>
using namespace std;

// ---------------- STRUCTURES ----------------

struct Doctor {
    int id;
    string name;
    string specialization;
    bool available = true;
};

struct Patient {
    int id;
    string name;
    int priority; // 1 = Critical, 2 = Normal

    // For priority queue
    bool operator<(const Patient& other) const {
        return priority > other.priority; // smaller number = higher priority
    }
};

struct Duty {
    int doctorId;
    string shift;
};

// ---------------- GLOBAL DATA ----------------

vector<Doctor> doctors;
priority_queue<Patient> patientQueue;

// ---------------- FILE HANDLING ----------------

void saveDoctors() {
    ofstream fout("doctors.txt");
    for (auto d : doctors) {
        fout << d.id << " " << d.name << " " << d.specialization << endl;
    }
    fout.close();
}

void loadDoctors() {
    ifstream fin("doctors.txt");
    Doctor d;
    while (fin >> d.id >> d.name >> d.specialization) {
        d.available = true;
        doctors.push_back(d);
    }
    fin.close();
}

// ---------------- FUNCTIONS ----------------

void addDoctor() {
    Doctor d;
    cout << "Enter ID: ";
    cin >> d.id;
    cout << "Enter Name: ";
    cin >> d.name;
    cout << "Enter Specialization: ";
    cin >> d.specialization;

    doctors.push_back(d);
    saveDoctors();

    cout << "Doctor Added!\n";
}

void addPatient() {
    Patient p;
    cout << "Enter ID: ";
    cin >> p.id;
    cout << "Enter Name: ";
    cin >> p.name;
    cout << "Priority (1 = Critical, 2 = Normal): ";
    cin >> p.priority;

    patientQueue.push(p);

    cout << "Patient Added to Queue!\n";
}

void showDoctors() {
    cout << "\n--- Doctors ---\n";
    for (auto d : doctors) {
        cout << d.id << " | " << d.name << " | " << d.specialization
             << " | " << (d.available ? "Available" : "Busy") << endl;
    }
}

void showQueue() {
    cout << "\n--- Patient Queue ---\n";
    priority_queue<Patient> temp = patientQueue;

    while (!temp.empty()) {
        Patient p = temp.top();
        temp.pop();
        cout << p.id << " | " << p.name << " | "
             << (p.priority == 1 ? "Critical" : "Normal") << endl;
    }
}

// ---------------- DUTY ROSTER ----------------

void generateDutyRoster() {
    cout << "\n--- Duty Roster (8 hr shifts) ---\n";

    string shifts[] = {"Morning", "Evening", "Night"};

    for (int i = 0; i < doctors.size(); i++) {
        cout << doctors[i].name << " -> " << shifts[i % 3] << endl;
    }
}

// ---------------- ASSIGNMENT ----------------

void assignDoctor() {
    if (patientQueue.empty()) {
        cout << "No patients in queue!\n";
        return;
    }

    Patient p = patientQueue.top();
    patientQueue.pop();

    for (auto &d : doctors) {
        if (d.available) {
            d.available = false;
            cout << "\nPatient " << p.name << " assigned to Dr. " << d.name << endl;
            return;
        }
    }

    cout << "No doctors available!\n";
}

// ---------------- MAIN MENU ----------------

int main() {
    loadDoctors();

    int choice;

    do {
        cout << "\n===== Hospital Management System =====\n";
        cout << "1. Add Doctor\n";
        cout << "2. Add Patient\n";
        cout << "3. Show Doctors\n";
        cout << "4. Show Patient Queue\n";
        cout << "5. Generate Duty Roster\n";
        cout << "6. Assign Doctor to Patient\n";
        cout << "0. Exit\n";
        cout << "Enter choice: ";
        cin >> choice;

        switch (choice) {
            case 1: addDoctor(); break;
            case 2: addPatient(); break;
            case 3: showDoctors(); break;
            case 4: showQueue(); break;
            case 5: generateDutyRoster(); break;
            case 6: assignDoctor(); break;
            case 0: cout << "Exiting...\n"; break;
            default: cout << "Invalid choice!\n";
        }

    } while (choice != 0);

    return 0;
}
