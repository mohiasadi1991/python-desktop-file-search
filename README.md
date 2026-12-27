
import os
from pathlib import Path

def format_size(size):
    for unit in ["B", "KB", "MB", "GB"]:
        if size < 1024:
            return f"{size:.2f} {unit}"
        size /= 1024
    return f"{size:.2f} TB"


def search_files(folder, keyword, extension):
    results = []

    for root, dirs, files in os.walk(folder):
        for filename in files:
            path = Path(root) / filename

            if keyword.lower() not in filename.lower():
                continue

            if extension:
                if path.suffix.lower() != extension.lower():
                    continue

            try:
                size = path.stat().st_size
                results.append({
                    "name": filename,
                    "path": str(path),
                    "size": format_size(size)
                })
            except OSError:
                continue

    return results


def display_results(results):
    if not results:
        print("\nNo matching files found.")
        return

    print(f"\nFound {len(results)} file(s):")
    print("-" * 60)

    for index, file in enumerate(results, start=1):
        print(f"{index}. {file['name']}")
        print(f"   Size: {file['size']}")
        print(f"   Path: {file['path']}")
        print("-" * 60)


def export_results(results):
    if not results:
        print("There are no results to export.")
        return

    output = Path("search_report.txt")

    with output.open("w", encoding="utf-8") as file:
        file.write("FILE SEARCH REPORT\n")
        file.write("=" * 50 + "\n\n")

        for item in results:
            file.write(f"Name: {item['name']}\n")
            file.write(f"Size: {item['size']}\n")
            file.write(f"Path: {item['path']}\n")
            file.write("-" * 50 + "\n")

    print(f"Report saved to: {output.resolve()}")


def main():
    last_results = []

    while True:
        print("\n===== DESKTOP FILE SEARCH =====")
        print("1. Search files")
        print("2. Export last search")
        print("3. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            folder = input("Enter folder path: ").strip()
            folder = Path(folder).expanduser()

            if not folder.is_dir():
                print("Invalid folder path.")
                continue

            keyword = input("Enter filename keyword: ").strip()
            extension = input(
                "Enter extension (e.g. .pdf), or leave empty: "
            ).strip()

            if extension and not extension.startswith("."):
                extension = "." + extension

            last_results = search_files(
                folder, keyword, extension
            )

            display_results(last_results)

        elif choice == "2":
            export_results(last_results)

        elif choice == "3":
            print("Goodbye!")
            break

        else:
            print("Invalid choice. Try again.")


if __name__ == "__main__":
    main()
