# Online-Ticket-Booking-System-Project
#"My project is an Online Ticket Booking System. It allows users to book tickets and check seat availability." "Manual ticket booking takes time and sometimes the same seat gets booked twice. I wanted to make the booking process faster and more accurate."
#include <iostream>
#include <vector>
using namespace std;

class Ticket
{
public:
    int id;
    string movieName;
    int availableSeats;
    int price;

    Ticket(int i, string name, int seats, int p)
    {
        id = i;
        movieName = name;
        availableSeats = seats;
        price = p;
    }
};

vector<Ticket> tickets;

// Add Ticket
void addTicket()
{
    int id, seats, price;
    string name;

    cout << "\nEnter Ticket ID: ";
    cin >> id;

    cin.ignore();

    cout << "Enter Movie Name: ";
    getline(cin, name);

    cout << "Enter Available Seats: ";
    cin >> seats;

    cout << "Enter Ticket Price: ";
    cin >> price;

    tickets.push_back(Ticket(id, name, seats, price));

    cout << "\nTicket Added Successfully.\n";
}

// View Tickets
void viewTickets()
{
    if (tickets.empty())
    {
        cout << "\nNo Tickets Available.\n";
        return;
    }

    cout << "\n-------------------------------\n";

    for (auto t : tickets)
    {
        cout << "Ticket ID : " << t.id << endl;
        cout << "Movie     : " << t.movieName << endl;
        cout << "Seats     : " << t.availableSeats << endl;
        cout << "Price     : Rs." << t.price << endl;
        cout << "-------------------------------\n";
    }
}

// Search Ticket
void searchTicket()
{
    int id;

    cout << "\nEnter Ticket ID: ";
    cin >> id;

    for (auto t : tickets)
    {
        if (t.id == id)
        {
            cout << "\nTicket Found\n";
            cout << "Movie : " << t.movieName << endl;
            cout << "Seats : " << t.availableSeats << endl;
            cout << "Price : Rs." << t.price << endl;
            return;
        }
    }

    cout << "\nTicket Not Found.\n";
}

// Book Ticket
void bookTicket()
{
    int id, seat;

    cout << "\nEnter Ticket ID: ";
    cin >> id;

    for (auto &t : tickets)
    {
        if (t.id == id)
        {
            cout << "Enter Number of Seats: ";
            cin >> seat;

            if (seat <= t.availableSeats)
            {
                t.availableSeats -= seat;

                cout << "\nBooking Successful\n";
                cout << "Total Amount = Rs." << seat * t.price << endl;
            }
            else
            {
                cout << "\nSeats Not Available\n";
            }
            return;
        }
    }

    cout << "\nTicket Not Found\n";
}

// Cancel Ticket
void cancelTicket()
{
    int id, seat;

    cout << "\nEnter Ticket ID: ";
    cin >> id;

    for (auto &t : tickets)
    {
        if (t.id == id)
        {
            cout << "Enter Seats to Cancel: ";
            cin >> seat;

            t.availableSeats += seat;

            cout << "\nTicket Cancelled Successfully.\n";
            return;
        }
    }

    cout << "\nTicket Not Found.\n";
}

int main()
{
    int choice;

    do
    {
        cout << "\n========== ONLINE TICKET BOOKING ==========\n";
        cout << "1. Add Ticket\n";
        cout << "2. View Tickets\n";
        cout << "3. Search Ticket\n";
        cout << "4. Book Ticket\n";
        cout << "5. Cancel Ticket\n";
        cout << "6. Exit\n";

        cout << "\nEnter Choice: ";
        cin >> choice;

        switch (choice)
        {
        case 1:
            addTicket();
            break;

        case 2:
            viewTickets();
            break;

        case 3:
            searchTicket();
            break;

        case 4:
            bookTicket();
            break;

        case 5:
            cancelTicket();
            break;

        case 6:
            cout << "\nThank You!\n";
            break;

        default:
            cout << "\nInvalid Choice\n";
        }

    } while (choice != 6);

    return 0;
}
