# Student Grade Calculator
# Week 2 Project - Control Flow & Data Structures
# Author: [Your Name]

import json
from datetime import datetime

# ── ANSI color codes ──────────────────────────────────────────────────────────
RESET  = "\033[0m"
BOLD   = "\033[1m"
RED    = "\033[91m"
YELLOW = "\033[93m"
GREEN  = "\033[92m"
CYAN   = "\033[96m"
BLUE   = "\033[94m"
MAGENTA= "\033[95m"

# ── Step 2: Grading functions ─────────────────────────────────────────────────

def calculate_grade(average):
    """Return (letter_grade, comment) based on average marks."""
    if average >= 90:
        return 'A', 'Excellent! Keep up the great work!'
    elif average >= 80:
        return 'B', "Very Good! You're doing well."
    elif average >= 70:
        return 'C', 'Good. Room for improvement.'
    elif average >= 60:
        return 'D', 'Needs Improvement. Please study more.'
    else:
        return 'F', 'Failed. Please seek help from teacher.'

def grade_color(grade):
    """Return ANSI color for a given letter grade."""
    return {
        'A': GREEN,
        'B': CYAN,
        'C': YELLOW,
        'D': MAGENTA,
        'F': RED,
    }.get(grade, RESET)

# ── Step 3 & 4: Input helpers ─────────────────────────────────────────────────

def get_valid_number(prompt, min_val=0, max_val=100):
    """Prompt until a float in [min_val, max_val] is entered."""
    while True:
        try:
            value = float(input(prompt))
            if min_val <= value <= max_val:
                return value
            print(f"  ⚠  Please enter a number between {min_val} and {max_val}.")
        except ValueError:
            print("  ⚠  Invalid input! Please enter a number.")

def get_positive_int(prompt):
    """Prompt until a positive integer is entered."""
    while True:
        try:
            value = int(input(prompt))
            if value > 0:
                return value
            print("  ⚠  Please enter a positive whole number.")
        except ValueError:
            print("  ⚠  Invalid input! Please enter a whole number.")

def get_non_empty_string(prompt):
    """Prompt until a non-blank string is entered."""
    while True:
        value = input(prompt).strip()
        if value:
            return value
        print("  ⚠  This field cannot be empty.")

# ── Step 4 & 5: Data collection & calculation ─────────────────────────────────

def collect_students():
    """Collect names and marks, return list of result dicts."""
    num_students = get_positive_int("Enter number of students: ")

    results = []

    for i in range(num_students):
        print(f"\n{BOLD}=== STUDENT {i + 1} of {num_students} ==={RESET}")

        name = get_non_empty_string("  Student name : ")

        print("  Enter marks (0 – 100):")
        math    = get_valid_number("    Math    : ")
        science = get_valid_number("    Science : ")
        english = get_valid_number("    English : ")

        average        = (math + science + english) / 3
        grade, comment = calculate_grade(average)

        results.append({
            'name'   : name,
            'math'   : math,
            'science': science,
            'english': english,
            'average': average,
            'grade'  : grade,
            'comment': comment,
        })

    return results

# ── Step 6: Display ───────────────────────────────────────────────────────────

def display_results(results):
    """Print a formatted, color-coded results table plus class statistics."""
    if not results:
        print("  No student data to display.")
        return

    print(f"\n{BOLD}{'=' * 72}{RESET}")
    print(f"{BOLD}{'RESULTS SUMMARY':^72}{RESET}")
    print(f"{BOLD}{'=' * 72}{RESET}")

    header = f"{'Name':<20} | {'Math':>5} | {'Sci':>5} | {'Eng':>5} | {'Avg':>5} | {'Gr':^3} | Comment"
    print(f"{BOLD}{header}{RESET}")
    print("-" * 72)

    for r in results:
        color = grade_color(r['grade'])
        row = (
            f"{r['name']:<20} | "
            f"{r['math']:>5.1f} | "
            f"{r['science']:>5.1f} | "
            f"{r['english']:>5.1f} | "
            f"{r['average']:>5.1f} | "
            f"{color}{r['grade']:^3}{RESET} | "
            f"{r['comment']}"
        )
        print(row)

    # ── Class statistics ──
    averages  = [r['average'] for r in results]
    class_avg = sum(averages) / len(averages)
    best      = results[averages.index(max(averages))]
    worst     = results[averages.index(min(averages))]

    grade_counts = {}
    for r in results:
        grade_counts[r['grade']] = grade_counts.get(r['grade'], 0) + 1

    print(f"\n{BOLD}{'=' * 72}{RESET}")
    print(f"{BOLD}{'CLASS STATISTICS':^72}{RESET}")
    print(f"{BOLD}{'=' * 72}{RESET}")
    print(f"  Total Students : {len(results)}")
    print(f"  Class Average  : {class_avg:.1f}")
    print(f"  {GREEN}Highest{RESET}         : {best['average']:.1f}  ({best['name']})")
    print(f"  {RED}Lowest{RESET}          : {worst['average']:.1f}  ({worst['name']})")

    print(f"\n  Grade Distribution:")
    for grade in ['A', 'B', 'C', 'D', 'F']:
        count = grade_counts.get(grade, 0)
        bar   = '█' * count
        color = grade_color(grade)
        print(f"    {color}{grade}{RESET}  {bar} ({count})")

# ── Step 7a: Search ───────────────────────────────────────────────────────────

def search_student(results):
    """Search for a student by name (case-insensitive partial match)."""
    if not results:
        print("  No data loaded yet.")
        return

    query   = input("  Enter name to search: ").strip().lower()
    matches = [r for r in results if query in r['name'].lower()]

    if not matches:
        print(f"  {RED}No student found matching '{query}'.{RESET}")
    else:
        display_results(matches)

# ── Step 7b: Save to file ─────────────────────────────────────────────────────

def save_results(results):
    """Save results to both a readable .txt and a .json file."""
    if not results:
        print("  Nothing to save.")
        return

    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

    # Plain text report
    txt_file = f"grades_{timestamp}.txt"
    with open(txt_file, 'w') as f:
        f.write("STUDENT GRADE REPORT\n")
        f.write(f"Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
        f.write("=" * 60 + "\n")
        f.write(f"{'Name':<20} | {'Avg':>5} | {'Grade':^5} | Comment\n")
        f.write("-" * 60 + "\n")
        for r in results:
            f.write(f"{r['name']:<20} | {r['average']:>5.1f} | {r['grade']:^5} | {r['comment']}\n")

        averages  = [r['average'] for r in results]
        class_avg = sum(averages) / len(averages)
        f.write("\n" + "=" * 60 + "\n")
        f.write(f"Class Average : {class_avg:.1f}\n")
        f.write(f"Total Students: {len(results)}\n")

    # JSON backup
    json_file = f"grades_{timestamp}.json"
    with open(json_file, 'w') as f:
        json.dump(results, f, indent=2)

    print(f"  {GREEN}✔ Saved text report : {txt_file}{RESET}")
    print(f"  {GREEN}✔ Saved JSON backup : {json_file}{RESET}")

# ── Step 7c: Menu system ──────────────────────────────────────────────────────

def print_menu():
    print(f"\n{BOLD}{'=' * 40}{RESET}")
    print(f"{BOLD}{'  STUDENT GRADE CALCULATOR':^40}{RESET}")
    print(f"{BOLD}{'=' * 40}{RESET}")
    print("  1. Enter student data")
    print("  2. View results")
    print("  3. Search for a student")
    print("  4. Save results to file")
    print("  5. Exit")
    print(f"{BOLD}{'-' * 40}{RESET}")

def main():
    results = []

    while True:
        print_menu()
        choice = input("  Choose an option (1-5): ").strip()

        if choice == '1':
            results = collect_students()
            print(f"\n  {GREEN}✔ Data collected for {len(results)} student(s).{RESET}")

        elif choice == '2':
            display_results(results)

        elif choice == '3':
            search_student(results)

        elif choice == '4':
            save_results(results)

        elif choice == '5':
            print(f"\n  {CYAN}Thank you for using the Grade Calculator. Goodbye!{RESET}\n")
            break

        else:
            print(f"  {RED}Invalid choice. Please enter a number from 1 to 5.{RESET}")

if __name__ == "__main__":
    main()
    
