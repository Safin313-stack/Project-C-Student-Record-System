<div align="center">

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1a0f2e,100:2d1560&height=200&section=header&text=Student+Record+System&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=A+terminal+based+student+record+tracker+with+file+persistence+in+C&descAlignY=60&descSize=14&descColor=94a3b8" width="100%"/>

<br/>

[![C](https://img.shields.io/badge/Language-C-00599C?style=flat-square&logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.linux.org/)
[![Compiler](https://img.shields.io/badge/Compiler-GCC%20-lm-f97316?style=flat-square)](https://gcc.gnu.org/)
[![Editor](https://img.shields.io/badge/Editor-VS%20Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)](https://code.visualstudio.com/)
[![MIT License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)
[![File Storage](https://img.shields.io/badge/Storage-students.txt-6b21a8?style=flat-square)]()

<br/>

<a href="https://github.com/Safin313-stack/Project-C-Student-Record-System/blob/main/(PROJECT)_Student_Record_System.c">
  <img src="https://img.shields.io/badge/-%F0%9F%92%BB%20%20VIEW%20SOURCE%20%20%E2%86%92-1a0f2e?style=for-the-badge&logoColor=white" alt="View Source" height="42"/>
</a>

<br/>
<sub>✦ Click above to view the full source code on GitHub ✦</sub>

<br/><br/>

</div>

---

<div align="center">

### 🎓 Features

| ➕ Add Student | 📋 Display All | 🔍 Search | 💾 Save to File | 📊 Auto Totals | 🎯 Attendance |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Add student with ID, name, 3 subject marks and attendance | Display all records in a clean formatted table | Search any student by name or ID | Saves all data to students.txt automatically | Auto-calculates total and average marks | Tracks attendance per student |

</div>

---

## 🖥️ Terminal Preview

```
No previous data found. Starting fresh.

==========================================
          🎓 Student Record System
==========================================
1. Add Student
2. Display Students
3. Search Student
4. Save and Exit
Choose option: 1

Enter student ID (e.g., 251-15-858): 251-15-858
Enter student name: safin
Enter marks for subject 1: 12
Enter marks for subject 2: 12
Enter marks for subject 3: 12
Enter attendance: 11
Student added successfully!

==========================================
Choose option: 2

ID            Name      Marks           Total   Average   Attendance
--------------------------------------------------------------------
251-15-858    safin     12   12   12    36      12.00     11

==========================================
Choose option: 4
Data saved successfully to students.txt
Exiting... Goodbye!
```

---

## 🧠 How It Works

### Struct-based Student Records

```c
struct Student {
    char  id[20];        // e.g. 251-15-858
    char  name[50];
    float marks[3];      // 3 subject marks
    float total;
    float average;
    int   attendance;
};
```

### Add Student with Auto Calculation

```c
void addStudent(struct Student s[], int *count) {
    printf("Enter student ID (e.g., 251-15-858): ");
    scanf("%s", s[*count].id);
    printf("Enter student name: ");
    scanf("%s", s[*count].name);

    float total = 0;
    for (int i = 0; i < 3; i++) {
        printf("Enter marks for subject %d: ", i + 1);
        scanf("%f", &s[*count].marks[i]);
        total += s[*count].marks[i];
    }
    printf("Enter attendance: ");
    scanf("%d", &s[*count].attendance);

    s[*count].total   = total;
    s[*count].average = total / 3.0;
    (*count)++;
    printf("Student added successfully!\n");
}
```

### Display All in Formatted Table

```c
void displayStudents(struct Student s[], int count) {
    printf("%-14s %-10s %-16s %-8s %-10s %s\n",
        "ID", "Name", "Marks", "Total", "Average", "Attendance");
    printf("--------------------------------------------------------------------\n");
    for (int i = 0; i < count; i++) {
        printf("%-14s %-10s %.0f  %.0f  %.0f   %-8.0f %-10.2f %d\n",
            s[i].id, s[i].name,
            s[i].marks[0], s[i].marks[1], s[i].marks[2],
            s[i].total, s[i].average, s[i].attendance);
    }
}
```

### Save to File and Load on Startup

```c
// Save all records to students.txt
void saveToFile(struct Student s[], int count) {
    FILE *fp = fopen("students.txt", "w");
    fprintf(fp, "%d\n", count);
    for (int i = 0; i < count; i++) {
        fprintf(fp, "%s %s %.0f %.0f %.0f %d\n",
            s[i].id, s[i].name,
            s[i].marks[0], s[i].marks[1], s[i].marks[2],
            s[i].attendance);
    }
    fclose(fp);
    printf("Data saved successfully to students.txt\n");
}

// Load existing records on startup
int loadFromFile(struct Student s[]) {
    FILE *fp = fopen("students.txt", "r");
    if (!fp) {
        printf("No previous data found. Starting fresh.\n");
        return 0;
    }
    int count;
    fscanf(fp, "%d", &count);
    for (int i = 0; i < count; i++) {
        fscanf(fp, "%s %s %f %f %f %d",
            s[i].id, s[i].name,
            &s[i].marks[0], &s[i].marks[1], &s[i].marks[2],
            &s[i].attendance);
        s[i].total   = s[i].marks[0] + s[i].marks[1] + s[i].marks[2];
        s[i].average = s[i].total / 3.0;
    }
    fclose(fp);
    return count;
}
```

---

## 🛠️ Compile and Run

### Prerequisites

- Linux OS
- GCC installed

```bash
# Check GCC
gcc --version

# Install if needed (Ubuntu/Debian)
sudo apt install gcc
```

### Compile

```bash
gcc -o student_record "(PROJECT)_Student_Record_System.c" -lm
```

### Run

```bash
./student_record
```

### One-liner

```bash
gcc -o student_record "(PROJECT)_Student_Record_System.c" -lm && ./student_record
```

> ⚠️ Data is saved to `students.txt` in the same directory as the executable

---

## 📁 Project Structure

```
Project-C-Student-Record-System/
│
├── 📄 (PROJECT)_Student_Record_System.c   ← Full source code
├── 📄 students.txt                        ← Auto-generated on Save and Exit
└── 📄 README.md                           ← Project documentation
```

---

## 🛠️ Tech Stack

```
┌──────────────────────────────────────────────────┐
│              C Console Application               │
├─────────────────┬────────────────────────────────┤
│  Language       │  C (C99 standard)              │
│  Compiler       │  GCC with -lm flag (Linux)     │
│  Editor         │  VS Code                       │
│  Libraries      │  stdio.h · stdlib.h · math.h   │
│  Storage        │  Text file (students.txt)      │
│  Platform       │  Linux                         │
└─────────────────┴────────────────────────────────┘
```

---

## 📚 Key Concepts Used

```
struct           → custom data type for Student records
fopen/fclose     → open and close files for read/write
fprintf/fscanf   → formatted file I/O (text file storage)
for loop         → iterate through student records
printf %-14s     → left-aligned formatted table columns
total / 3.0      → average marks calculation
linear search    → search student by name or ID
-lm flag         → link math library at compile time
```

---

<div align="center">

## 👤 Developer

<br/>

**Saharia Hassan Safin**
C Developer · Front-end Developer

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Safin313--stack-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Safin313-stack)
&nbsp;
[![Source Code](https://img.shields.io/badge/Source%20Code-View%20File-1a0f2e?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Safin313-stack/Project-C-Student-Record-System/blob/main/(PROJECT)_Student_Record_System.c)

<br/>

*"Every student's record — saved, searched, and never forgotten"* 🎓

<br/>

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2d1560,50:1a0f2e,100:0d1117&height=120&section=footer" width="100%"/>

<sub>MIT License · © 2025 Saharia Hassan Safin · ⭐ Star this repo if it helped you!</sub>

</div>
