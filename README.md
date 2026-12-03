# Simple-Hotel-Management-System-in-C-
This beginner C++ program manages hotel rooms, guest bookings, and billing using text files. It lets you view room availability, book a room with customer details, see all bookings, and calculate checkout bills with tax. All room and booking data saves automatically in files so you can easily upload it to GitHub.

#include <fstream>
#include <iostream>
#include <string>
#include <vector>

struct Room {
    int number;
    std::string type;
    double price;
    bool occupied;
};

struct Booking {
    int roomNumber;
    std::string guestName;
    std::string phone;
    int nights;
    double totalBill;
};

void saveRooms(const std::vector<Room>& rooms) {
    std::ofstream out("rooms.txt");
    for (const auto& r : rooms) {
        out << r.number << " " << r.type << " " << r.price << " " << r.occupied << "\n";
    }
}

void loadRooms(std::vector<Room>& rooms) {
    rooms.clear();
    std::ifstream in("rooms.txt");
    if (!in) {
        rooms = {
            {101, "Standard", 2000.0, false},
            {102, "Standard", 2000.0, false},
            {201, "Deluxe", 4000.0, false},
            {202, "Suite", 7000.0, false}
        };
        saveRooms(rooms);
        return;
    }
    Room r;
    while (in >> r.number >> r.type >> r.price >> r.occupied) {
        rooms.push_back(r);
    }
}

void saveBooking(const Booking& b) {
    std::ofstream out("bookings.txt", std::ios::app);
    out << b.roomNumber << " | " << b.guestName << " | " << b.phone
        << " | Nights: " << b.nights << " | Bill: Rs." << b.totalBill << "\n";
}

void viewBookings() {
    std::ifstream in("bookings.txt");
    if (!in) {
        std::cout << "No bookings saved yet.\n";
        return;
    }
    std::string line;
    std::cout << "\n--- Saved Bookings ---\n";
    while (std::getline(in, line)) {
        std::cout << line << "\n";
    }
}

int main() {
    std::vector<Room> rooms;
    loadRooms(rooms);

    int choice;
    do {
        std::cout << "\n1. View Rooms\n2. Book Room\n3. Checkout & Bill\n4. View Bookings\n5. Exit\nChoice: ";
        std::cin >> choice;

        if (choice == 1) {
            std::cout << "\n--- Rooms ---\n";
            for (const auto& r : rooms) {
                std::cout << "Room " << r.number << " (" << r.type << ") - Rs." << r.price
                          << " - " << (r.occupied ? "Occupied" : "Available") << "\n";
            }
        } else if (choice == 2) {
            int roomNum;
            std::cout << "Enter room number: ";
            std::cin >> roomNum;
            std::cin.ignore();

            bool found = false;
            for (auto& r : rooms) {
                if (r.number == roomNum) {
                    found = true;
                    if (r.occupied) {
                        std::cout << "Room is already occupied.\n";
                    } else {
                        Booking b;
                        b.roomNumber = r.number;
                        std::cout << "Guest name: ";
                        std::getline(std::cin, b.guestName);
                        std::cout << "Phone number: ";
                        std::getline(std::cin, b.phone);
                        std::cout << "Number of nights: ";
                        std::cin >> b.nights;

                        double subtotal = r.price * b.nights;
                        b.totalBill = subtotal * 1.12; // 12% tax
                        r.occupied = true;

                        saveRooms(rooms);
                        saveBooking(b);
                        std::cout << "Booked! Total bill (with 12% tax): Rs." << b.totalBill << "\n";
                    }
                    break;
                }
            }
            if (!found) {
                std::cout << "Room not found.\n";
            }
        } else if (choice == 3) {
            int roomNum;
            std::cout << "Enter room number to checkout: ";
            std::cin >> roomNum;
            bool found = false;
            for (auto& r : rooms) {
                if (r.number == roomNum) {
                    found = true;
                    r.occupied = false;
                    saveRooms(rooms);
                    std::cout << "Checkout complete. Room " << r.number << " is now available.\n";
                    break;
                }
            }
            if (!found) {
                std::cout << "Room not found.\n";
            }
        } else if (choice == 4) {
            viewBookings();
        }
    } while (choice != 5);

    return 0;
}
