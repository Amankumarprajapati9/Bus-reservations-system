# Bus-reservations-system
Bus Reservation System is a C-based application that lets users search for buses, check seat availability, book and cancel tickets, change seats, and manage reservations. It also has an admin panel for handling buses, users, bookings, waitlists, and revenue. This makes the reservation process efficient and organized.
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define ADMIN_KEY "admin@123"
#define MAX_BUSES 100
#define MAX_SEATS 50
char Username[20] = "";
struct user
{
    char username[20];
    char password[20];
    int role;
};
struct time
{
    int hrs, min;
};
struct Bus
{
    int busNumber;
    char name[20];
    char type[10];
    char source[50];
    char dest[50];
    struct time arv_time;
    struct time dept_time;
    int total_seats;
    int booked_seats[MAX_SEATS];
    float fare;
};
struct Booking
{
    char pnr[20];
    char passenger_username[20];
    char passenger_name[20];
    char phone[15];
    int age;
    char gender[8];
    int bus_id;
    int seat_no;
    char journey_date[11];
    float fare_paid;
    int is_cancelled;
};
struct Waitlist
{
    char passenger_username[20];
    char passenger_name[20];
    char phone[15];
    int age;
    char gender[8];
    int bus_id;
    char journey_date[11];
};
struct Bus buses[MAX_BUSES];
int busCount = 0;
int isValidUsername(char[]);
int isValidPass(char[]);
int isValidName(char[]);
int isValidPhone(char[]);
int isValidGender(char[]);
int isValidDate(char[]);
int isValidTime(struct time);
int userDupl(char[]);
int busDupl(int);
void signupUser();
int loginUser();
void viewUsers();
int loadBuses();
void saveBuses();
void addBus();
void editBus();
void viewBuses();
void removeBus();
void viewBookings();
void viewMyBookings();
void searchBooking();
void searchBusesByRoute();
void viewOverview();
void reserveBus();
int allocateSeat(struct Bus *);
void addToWaitlist(int busId);
void processWaitlist(int busId, int freedSeat);
void generatePNR(char[]);
void checkReservation();
void cancelReservation();
void checkSeats();
void changeSeat();
void user_menu();
void admin_menu();
void main()
{
    int opt, role;
    do
    {
        printf("---------------------------------------\n");
        printf("         Bus Reservation System        \n");
        printf("---------------------------------------\n");
        printf("1. Login\n2. Signup\n0. Exit\n");
        printf("Enter Choice: ");
        scanf("%d", &opt);
        getchar();
        switch (opt)
        {
        case 1:
            role = loginUser();
            if (role == 1)
            {
                printf("\nWelcome back, %s!\n\n", Username);
                user_menu();
            }
            else if (role == 2)
            {
                printf("\nWelcome back, %s! (Admin)\n\n", Username);
                admin_menu();
            }
            else
            {
                printf("Login Unsuccessful.\n");
            }
            break;
        case 2:
            signupUser();
            break;
        case 0:
            exit(1);
        }
    } while (1);
}
void user_menu()
{
    int ch;
    do
    {
        printf("---------------------------------------\n");
        printf("               User Panel              \n");
        printf("---------------------------------------\n");
        printf("1. Search Buses by Route\n");
        printf("2. Active Buses List\n");
        printf("3. Reserve a Bus\n");
        printf("4. Check Reservation\n");
        printf("5. My Bookings\n");
        printf("6. Cancel Reservation\n");
        printf("7. Check Seat Availability\n");
        printf("8. Change Seat\n");
        printf("0. Logout\n");
        printf("Enter Choice: ");
        scanf("%d", &ch);
        getchar();
        switch (ch)
        {
        case 1:
            searchBusesByRoute();
            break;
        case 2:
            viewBuses();
            break;
        case 3:
            reserveBus();
            break;
        case 4:
            checkReservation();
            break;
        case 5:
            viewMyBookings();
            break;
        case 6:
            cancelReservation();
            break;
        case 7:
            checkSeats();
            break;
        case 8:
            changeSeat();
            break;
        case 0:
            return;
        }
    } while (1);
}
void admin_menu()
{
    int ch;
    do
    {
        printf("---------------------------------------\n");
        printf("               Admin Panel             \n");
        printf("---------------------------------------\n");
        printf("1. Add a Bus\n");
        printf("2. View all Buses\n");
        printf("3. Edit a Bus\n");
        printf("4. Remove a Bus\n");
        printf("5. View all Bookings\n");
        printf("6. Search Booking by PNR\n");
        printf("7. View Overview & Revenue\n");
        printf("8. View all Users\n");
        printf("0. Logout\n");
        printf("Enter Choice: ");
        scanf(" %d", &ch);
        switch (ch)
        {
        case 1:
            addBus();
            break;
        case 2:
            viewBuses();
            break;
        case 3:
            editBus();
            break;
        case 4:
            removeBus();
            break;
        case 5:
            viewBookings();
            break;
        case 6:
            searchBooking();
            break;
        case 7:
            viewOverview();
            break;
        case 8:
            viewUsers();
            break;
        case 0:
            return;
        }
    } while (1);
}
int loadBuses()
{
    FILE *fp = fopen("bus.dat", "rb");
    busCount = 0;
    if (fp == NULL)
        return 0;
    while (busCount < MAX_BUSES && fread(&buses[busCount], sizeof(struct Bus), 1, fp))
        busCount++;
    fclose(fp);
    return busCount;
}
void saveBuses()
{
    FILE *fp = fopen("bus.dat", "wb");
    if (fp == NULL)
    {
        printf("Error saving bus data!\n");
        return;
    }
    fwrite(buses, sizeof(struct Bus), busCount, fp);
    fclose(fp);
}
int isValidUsername(char username[])
{
    int len = strlen(username);
    if (len < 3 || len > 15)
        return 0;
    if (!((username[0] >= 'a' && username[0] <= 'z') || (username[0] >= 'A' && username[0] <= 'Z')))
        return 0;
    for (int i = 1; i < len; i++)
        if (!((username[i] >= 'a' && username[i] <= 'z') || (username[i] >= 'A' && username[i] <= 'Z') ||
              (username[i] >= '0' && username[i] <= '9') || username[i] == '_'))
            return 0;
    return 1;
}
int isValidPass(char pass[])
{
    int len = strlen(pass);
    int hasLower = 0, hasUpper = 0, hasDigit = 0;
    if (len < 8)
        return 0;
    for (int i = 0; i < len; i++)
    {
        if ((pass[i] >= 'a' && pass[i] <= 'z'))
            hasLower = 1;
        if ((pass[i] >= 'A' && pass[i] <= 'Z'))
            hasUpper = 1;
        if ((pass[i] >= '0' && pass[i] <= '9'))
            hasDigit = 1;
    }
    if (hasLower && hasUpper && hasDigit)
        return 1;
    return 0;
}
int isValidName(char name[])
{
    int len = strlen(name);
    if (len < 3 || len > 20)
        return 0;
    for (int i = 0; i < len; i++)
        if (!((name[i] >= 'a' && name[i] <= 'z') || (name[i] >= 'A' && name[i] <= 'Z') || name[i] == ' '))
            return 0;
    return 1;
}
int isValidPhone(char phone[])
{
    if (strlen(phone) != 10)
        return 0;
    if (phone[0]=='0')
        return 0;
    for (int i = 0; i < 10; i++)
        if (phone[i] < '0' || phone[i] > '9')
            return 0;
    return 1;
}
int isValidGender(char g[])
{
    if (strcasecmp(g, "male") == 0 ||
        strcasecmp(g, "female") == 0 ||
        strcasecmp(g, "other") == 0 ||
        strcasecmp(g, "m") == 0 ||
        strcasecmp(g, "f") == 0 ||
        strcasecmp(g, "o") == 0)
        return 1;
    return 0;
}
int isValidDate(char date[])
{
    if (strlen(date) != 10)
        return 0;
    if (date[2] != '/' || date[5] != '/')
        return 0;
    for (int i = 0; i < 10; i++)
    {
        if (i == 2 || i == 5)
            continue;
        if (date[i] < '0' || date[i] > '9')
            return 0;
    }
    int day = (date[0] - '0') * 10 + (date[1] - '0');
    int mon = (date[3] - '0') * 10 + (date[4] - '0');
    int year = (date[6] - '0') * 1000 + (date[7] - '0') * 100 + (date[8] - '0') * 10 + (date[9] - '0');
    if (mon < 1 || mon > 12)
        return 0;
    if (day < 1 || day > 31)
        return 0;
    if (year < 2026)
        return 0;
    int dim[] = {0, 31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (day > dim[mon])
        return 0;
    return 1;
}
int isValidTime(struct time t)
{
    if (t.hrs < 0 || t.hrs > 23 || t.min < 0 || t.min > 59)
        return 0;
    return 1;
}
int loginUser()
{
    struct user u;
    FILE *fp;
    int attempts = 3;
    do
    {
        printf("\n===== LOGIN (%d attempt left) =====\n", attempts);
        fp = fopen("users.dat", "rb");
        if (fp == NULL)
        {
            printf("No users registered yet.\n");
            return 0;
        }
        char username[20], password[20];
        printf("Enter Username: ");
        gets(username);
        printf("Enter Password: ");
        gets(password);
        while (fread(&u, sizeof(u), 1, fp))
        {
            if (strcmp(u.username, username) == 0 &&
                strcmp(u.password, password) == 0)
            {
                fclose(fp);
                strcpy(Username, u.username);
                printf("Login Successful! (%s)\n", u.role == 2 ? "ADMIN" : "USER");
                return u.role;
            }
        }
        fclose(fp);
        attempts--;
        if (attempts > 0)
            printf("Invalid Username or Password!\n");
    } while (attempts > 0);
    printf("\nToo many failed attempts!\n");
    return 0;
}
int userDupl(char inname[])
{
    struct user u;
    FILE *fp = fopen("users.dat", "rb");
    if (fp == NULL)
        return 0;
    while (fread(&u, sizeof(u), 1, fp))
    {
        if (strcmp(u.username, inname) == 0)
        {
            fclose(fp);
            return 1;
        }
    }
    fclose(fp);
    return 0;
}
void signupUser()
{
    struct user u;
    char ch, key[20];
    FILE *fp;
    while (1)
    {
        printf("Enter Username: ");
        gets(u.username);
        if (!isValidUsername(u.username))
        {
            printf("Invalid username. Must be 3-15 chars, start with a letter.\n");
            continue;
        }
        if (userDupl(u.username))
        {
            printf("Username already exists. Try again.\n");
            continue;
        }
        else
            break;
    }
    while (1)
    {
        printf("Enter Password: ");
        gets(u.password);
        if (!isValidPass(u.password))
        {
            printf("Weak Password entered.\nPassword must contain min 8 chars, has atleast 1 digit, lowercase & uppercase\n");
        }
        else
            break;
    }
    printf("Signing up as admin? (Y/N): ");
    scanf(" %c", &ch);
    getchar();
    u.role = 1;
    if (ch == 'y' || ch == 'Y')
    {
        printf("Enter admin key: ");
        gets(key);
        if (strcmp(key, ADMIN_KEY) == 0)
        {
            u.role = 2;
            printf("Admin access granted.\n");
        }
        else
        {
            printf("Wrong key. Registered as normal user.\n");
        }
    }
    fp = fopen("users.dat", "ab");
    if (fp == NULL)
    {
        printf("Error saving user!\n");
        return;
    }
    fwrite(&u, sizeof(u), 1, fp);
    fclose(fp);
    printf("Sign up Successful.\n");
}
void viewUsers()
{
    struct user u;
    FILE *fp = fopen("users.dat", "rb");
    if (fp == NULL)
    {
        printf("No users found!\n");
        return;
    }
    printf("\n=========== REGISTERED USERS ===========\n");
    int count = 0;
    while (fread(&u, sizeof(u), 1, fp))
    {
        count++;
        printf("\n---------------------------------\n");
        printf("User ID  : %d\n", count);
        printf("Username : %s\n", u.username);
        printf("Role     : %s\n", u.role == 2 ? "ADMIN" : "USER");
        printf("---------------------------------\n");
    }
    if (count == 0)
        printf("No users found!\n");
    else
        printf("\nTotal Users: %d\n", count);
    fclose(fp);
}
int busDupl(int busNumber)
{
    loadBuses();
    for (int i = 0; i < busCount; i++)
        if (buses[i].busNumber == busNumber)
            return 1;
    return 0;
}
void addBus()
{
    struct Bus b;
    FILE *fp;
    printf("\nEnter bus details:\n");
    printf("Bus Number: ");
    scanf("%d", &b.busNumber);
    getchar();
    if (busDupl(b.busNumber))
    {
        printf("Bus number %d already exists!\n", b.busNumber);
        return;
    }
    while (1)
    {
        printf("Bus Name: ");
        gets(b.name);
        if (!isValidName(b.name))
        {
            printf("Invalid Bus Name! Try again.\n");
            continue;
        }
        else
            break;
    }
    printf("Bus Type: ");
    gets(b.type);
    printf("Number of Seats (max %d): ", MAX_SEATS);
    scanf("%d", &b.total_seats);
    if (b.total_seats < 1 || b.total_seats > MAX_SEATS)
    {
        printf("Seats must be 1-%d!\n", MAX_SEATS);
        return;
    }
    getchar();
    while (1)
    {
        printf("Source: ");
        gets(b.source);
        if (!isValidName(b.source))
        {
            printf("Invalid Place! Try again.\n");
            continue;
        }
        else
            break;
    }
    while(1)
    {
        printf("Departure time (hh:mm)(24-hour format): ");
        scanf("%d:%d", &b.dept_time.hrs, &b.dept_time.min);
        getchar();
        if (!isValidTime(b.dept_time))
        {
            printf("Invalid time! Try again.\n");
            continue;
        }
        break;
    }
    while (1)
    {
        printf("Destination: ");
        gets(b.dest);
        if (!isValidName(b.dest))
        {
            printf("Invalid Place! Try again.\n");
            continue;
        }
        else
            break;
    }
    while(1)
    {
        printf("Arrival time (hh:mm)(24-hour format): ");
        scanf("%d:%d", &b.arv_time.hrs, &b.arv_time.min);
        getchar();
        if (!isValidTime(b.arv_time))
        {
            printf("Invalid time! Try again.\n");
            continue;
        }
        break;
    }
    while(1)
    {
        printf("Fare per seat: ");
        scanf("%f", &b.fare);
        getchar();
        if (b.fare < 0)
        {
            printf("Fare cannot be negative!\n");
            continue;
        }
        break;
    }
    for (int i = 0; i < b.total_seats; i++)
    {
        b.booked_seats[i] = 0;
    }
    fp = fopen("bus.dat", "ab");
    if (fp == NULL)
    {
        printf("Could not access bus records.\n");
        return;
    }
    fwrite(&b, sizeof(b), 1, fp);
    fclose(fp);
    printf("Bus %d added successfully!\n", b.busNumber);
}
void editBus()
{
    loadBuses();
    if (busCount == 0)
    {
        printf("No buses found!\n");
        return;
    }
    int busId;
    printf("Enter Bus Number to edit: ");
    scanf("%d", &busId);
    getchar();
    int idx = -1;
    for (int i = 0; i < busCount; i++)
        if (buses[i].busNumber == busId)
        {
            idx = i;
            break;
        }
    if (idx == -1)
    {
        printf("Bus not found!\n");
        return;
    }
    struct Bus *b = &buses[idx];
    int ch;
    printf("\nWhat would you like to edit?\n");
    printf("1. Name       (%s)\n", b->name);
    printf("2. Type       (%s)\n", b->type);
    printf("3. Source     (%s)\n", b->source);
    printf("4. Destination(%s)\n", b->dest);
    printf("5. Departure  (%02d:%02d)\n", b->dept_time.hrs, b->dept_time.min);
    printf("6. Arrival    (%02d:%02d)\n", b->arv_time.hrs, b->arv_time.min);
    printf("7. Fare       (%.2f)\n", b->fare);
    printf("0. Cancel\n");
    printf("Enter Choice: ");
    scanf("%d", &ch);
    getchar();
    switch (ch)
    {
    case 1:
        while (1)
        {
            printf("New Name: ");
            gets(b->name);
            if (!isValidName(b->name))
            {
                printf("Invalid Name! Try again.\n");
                continue;
            }
            else
                break;
        }
        break;
    case 2:
        printf("New type: ");
        gets(b->type);
        break;
    case 3:
        while (1)
        {
            printf("New Source: ");
            gets(b->source);
            if (!isValidName(b->source))
            {
                printf("Invalid Place! Try again.\n");
                continue;
            }
            else
                break;
        }
        break;
    case 4:
        while (1)
        {
            printf("New Destination: ");
            gets(b->dest);
            if (!isValidName(b->dest))
            {
                printf("Invalid Place! Try again.\n");
                continue;
            }
            else
                break;
        }
        break;
    case 5:
        printf("New departure time (hh:mm): ");
        scanf("%d:%d", &b->dept_time.hrs, &b->dept_time.min);
        getchar();
        break;
    case 6:
        printf("New arrival time (hh:mm): ");
        scanf("%d:%d", &b->arv_time.hrs, &b->arv_time.min);
        getchar();
        break;
    case 7:
        printf("New fare: ");
        scanf("%f", &b->fare);
        getchar();
        if (b->fare < 0)
        {
            printf("Fare cannot be negative. Edit cancelled.\n");
            return;
        }
        break;
    case 0:
        return;
    default:
        printf("Invalid choice.\n");
        return;
    }
    saveBuses();
    printf("Bus updated successfully!\n");
}
void viewBuses()
{
    loadBuses();
    if (busCount == 0)
    {
        printf("No buses found!\n");
        return;
    }
    printf("\n%-6s %-20s %-10s %-20s %-8s %-20s %-8s %s\n",
           "BusNo", "Name(Type)", "", "Source", "Depart",
           "Destination", "Arrive", "Fare");
    printf("----------------------------------------------------------------------\n");
    for (int i = 0; i < busCount; i++)
    {
        struct Bus *b = &buses[i];
        printf("%-6d %-20s %-10s %-20s %02d:%02d  %-20s %02d:%02d  Rs.%.2f\n",
               b->busNumber, b->name, b->type,
               b->source, b->dept_time.hrs, b->dept_time.min,
               b->dest, b->arv_time.hrs, b->arv_time.min,
               b->fare);
    }
}
void searchBusesByRoute()
{
    loadBuses();
    char source[50], dest[50];
    int found = 0;
    printf("Enter Source : ");
    gets(source);
    printf("Enter Destination : ");
    gets(dest);
    printf("\n========== MATCHING BUSES ==========\n");
    for (int i = 0; i < busCount; i++)
    {
        struct Bus *b = &buses[i];
        if (strcmp(b->source, source) == 0 && strcmp(b->dest, dest) == 0)
        {
            int avail_seats = 0;
            for (int j = 0; j < b->total_seats; j++)
                if (!(b->booked_seats[j]))
                    avail_seats++;
            printf("\nBus %d - %s (%s)\n", b->busNumber, b->name, b->type);
            printf("Route     : %s (%02d:%02d)  ->  %s (%02d:%02d)\n",
                   b->source, b->dept_time.hrs, b->dept_time.min,
                   b->dest, b->arv_time.hrs, b->arv_time.min);
            printf("Fare      : Rs.%.2f\n", b->fare);
            printf("Available : %d / %d seats\n", avail_seats, b->total_seats);
            found++;
        }
    }
    if (!found)
        printf("No buses found for this route.\n");
}
void removeBus()
{
    struct Booking bk;
    FILE *fBk;
    int busId, found = 0, hasBooking = 0;
    printf("Enter Bus Number to remove: ");
    scanf("%d", &busId);
    getchar();
    fBk = fopen("booking.dat", "rb");
    if (fBk != NULL)
    {
        while (fread(&bk, sizeof(bk), 1, fBk))
            if (bk.bus_id == busId && !bk.is_cancelled)
            {
                hasBooking = 1;
                break;
            }
        fclose(fBk);
    }
    if (hasBooking)
    {
        printf("Cannot remove bus - active bookings exist.\n");
        return;
    }
    loadBuses();
    for (int i = 0; i < busCount; i++)
    {
        if (buses[i].busNumber == busId)
        {
            found = 1;
            for (int j = i; j < busCount - 1; j++)
                buses[j] = buses[j + 1];
            busCount--;
            break;
        }
    }
    if (found)
    {
        saveBuses();
        printf("Bus removed successfully!\n");
    }
    else
        printf("Bus not found!\n");
}
void viewBookings()
{
    struct Booking bk;
    FILE *fp = fopen("booking.dat", "rb");
    if (fp == NULL)
    {
        printf("No bookings found!\n");
        return;
    }
    int total = 0, cancelled = 0;
    printf("\n=========== ALL BOOKINGS ===========\n");
    while (fread(&bk, sizeof(bk), 1, fp))
    {
        printf("\n---------------------------------\n");
        printf("PNR        : %s\n", bk.pnr);
        printf("User       : %s\n", bk.passenger_username);
        printf("Passenger  : %s\n", bk.passenger_name);
        printf("Phone      : %s\n", bk.phone);
        printf("Age        : %d\n", bk.age);
        printf("Gender     : %s\n", bk.gender);
        printf("Bus ID     : %d\n", bk.bus_id);
        printf("Seat No    : %d\n", bk.seat_no);
        printf("Date       : %s\n", bk.journey_date);
        printf("Fare       : Rs.%.2f\n", bk.fare_paid);
        printf("Status     : %s\n", bk.is_cancelled ? "CANCELLED" : "CONFIRMED");
        printf("---------------------------------\n");
        total++;
        if (bk.is_cancelled)
            cancelled++;
    }
    printf("\nTotal: %d  |  Active: %d  |  Cancelled: %d\n",
           total, total - cancelled, cancelled);
    fclose(fp);
}
void viewMyBookings()
{
    struct Booking bk;
    FILE *fp = fopen("booking.dat", "rb");
    if (fp == NULL)
    {
        printf("No bookings found!\n");
        return;
    }
    int found = 0;
    printf("\n=========== MY BOOKINGS (%s) ===========\n", Username);
    while (fread(&bk, sizeof(bk), 1, fp))
    {
        if (strcmp(bk.passenger_username, Username) == 0)
        {
            found++;
            printf("\n---------------------------------\n");
            printf("PNR    : %s\n", bk.pnr);
            printf("Name   : %s\n", bk.passenger_name);
            printf("Bus ID : %d\n", bk.bus_id);
            printf("Seat   : %d\n", bk.seat_no);
            printf("Date   : %s\n", bk.journey_date);
            printf("Fare   : Rs.%.2f\n", bk.fare_paid);
            printf("Status : %s\n", bk.is_cancelled ? "CANCELLED" : "CONFIRMED");
            printf("---------------------------------\n");
        }
    }
    if (!found)
        printf("You have no bookings.\n");
    fclose(fp);
}

void searchBooking()
{
    struct Booking bk;
    struct Bus b;
    FILE *fpBook, *fpBus;
    char pnr[20];
    int found = 0;
    printf("Enter PNR to search: ");
    scanf("%s", pnr);
    getchar();
    fpBook = fopen("booking.dat", "rb");
    if (fpBook == NULL)
    {
        printf("No bookings found!\n");
        return;
    }
    while (fread(&bk, sizeof(bk), 1, fpBook))
    {
        if (strcmp(bk.pnr, pnr) == 0)
        {
            found = 1;
            printf("\n=========== BOOKING FOUND ===========\n");
            printf("PNR        : %s\n", bk.pnr);
            printf("User       : %s\n", bk.passenger_username);
            printf("Passenger  : %s\n", bk.passenger_name);
            printf("Phone      : %s\n", bk.phone);
            printf("Age        : %d\n", bk.age);
            printf("Gender     : %s\n", bk.gender);
            printf("Bus ID     : %d\n", bk.bus_id);
            printf("Seat No    : %d\n", bk.seat_no);
            printf("Date       : %s\n", bk.journey_date);
            printf("Fare       : Rs.%.2f\n", bk.fare_paid);
            printf("Status     : %s\n", bk.is_cancelled ? "CANCELLED" : "CONFIRMED");
            fpBus = fopen("bus.dat", "rb");
            if (fpBus != NULL)
            {
                while (fread(&b, sizeof(b), 1, fpBus))
                {
                    if (b.busNumber == bk.bus_id)
                    {
                        printf("Route      : %s -> %s\n", b.source, b.dest);
                        printf("Departure  : %02d:%02d\n",
                               b.dept_time.hrs, b.dept_time.min);
                        printf("Arrival    : %02d:%02d\n",
                               b.arv_time.hrs, b.arv_time.min);
                        break;
                    }
                }
                fclose(fpBus);
            }
            printf("=====================================\n");
            fclose(fpBook);
            return;
        }
    }
    fclose(fpBook);
    if (!found)
        printf("PNR not found!\n");
}
void viewOverview()
{
    struct Booking bk;
    FILE *fpBook;
    int totalBookings = 0, cancelledBookings = 0, activeBookings = 0;
    float totalRevenue = 0, lostRevenue = 0;
    fpBook = fopen("booking.dat", "rb");
    if (fpBook != NULL)
    {
        while (fread(&bk, sizeof(bk), 1, fpBook))
        {
            totalBookings++;
            if (bk.is_cancelled)
            {
                lostRevenue += bk.fare_paid;
                cancelledBookings++;
            }
            else
            {
                totalRevenue += bk.fare_paid;
                activeBookings++;
            }
        }
        fclose(fpBook);
    }
    loadBuses();
    printf("\n=====================================\n");
    printf("        SYSTEM OVERVIEW DASHBOARD    \n");
    printf("=====================================\n");
    printf("Total Buses          : %d\n", busCount);
    printf("Total Bookings       : %d\n", totalBookings);
    printf("Active Bookings      : %d\n", activeBookings);
    printf("Cancelled Bookings   : %d\n", cancelledBookings);
    printf("-------------------------------------\n");
    printf("Total Revenue (Rs.)  : %.2f\n", totalRevenue);
    printf("Revenue Lost  (Rs.)  : %.2f\n", lostRevenue);
    printf("=====================================\n");
}
void generatePNR(char pnr[])
{
    FILE *fp = fopen("pnr.txt", "r");
    int counter = 1000;
    if (fp != NULL)
    {
        fscanf(fp, "%d", &counter);
        fclose(fp);
    }
    sprintf(pnr, "PNR_2026_%d", counter++);
    fp = fopen("pnr.txt", "w");
    if (fp)
    {
        fprintf(fp, "%d", counter);
        fclose(fp);
    }
}
int allocateSeat(struct Bus *b)
{
    int seat;
    printf("\nSeat Map  (O = Available  X = Booked):\n");
    for (int i = 0; i < b->total_seats; i++)
    {
        printf("%2d:%-2s  ", i + 1, b->booked_seats[i] ? "X" : "O");
        if ((i + 1) % 10 == 0)
            printf("\n");
    }
    printf("\nEnter seat number (1-%d): ", b->total_seats);
    scanf("%d", &seat);
    getchar();
    if (seat < 1 || seat > b->total_seats)
    {
        printf("Invalid seat number!\n");
        return -1;
    }
    if (b->booked_seats[seat - 1])
    {
        printf("Seat already booked!\n");
        return -1;
    }
    b->booked_seats[seat - 1] = 1;
    return seat;
}
void addToWaitlist(int busId)
{
    struct Waitlist w;
    FILE *fp;
    strcpy(w.passenger_username, Username);
    w.bus_id = busId;
    while (1)
    {
        printf("Enter Passenger Name: ");
        gets(w.passenger_name);
        if (!isValidName(w.passenger_name))
        {
            printf("Invalid Name. Try again.\n");
        }
        else
            break;
    }
    while (1)
    {
        printf("Enter Phone (10 digits): ");
        gets(w.phone);
        if (isValidPhone(w.phone))
            break;
        printf("Invalid phone number!\n");
    }
    printf("Enter Age: ");
    scanf("%d", &w.age);
    getchar();
    while (1)
    {
        printf("Enter Gender (m/f/0): ");
        gets(w.gender);
        if (isValidGender(w.gender))
            break;
        printf("Invalid Gender!\n");
    }
    while (1)
    {
        printf("Enter Journey Date (DD/MM/YYYY): ");
        gets(w.journey_date);
        if (isValidDate(w.journey_date))
            break;
        printf("Invalid date! Use DD/MM/YYYY with a future date.\n");
    }
    fp = fopen("waitlist.dat", "ab");
    if (fp == NULL)
    {
        printf("Error saving to waitlist!\n");
        return;
    }
    fwrite(&w, sizeof(w), 1, fp);
    fclose(fp);
    printf("Added to waitlist! A seat will be auto-assigned if one becomes free.\n");
}
void processWaitlist(int busId, int freedSeat)
{
    struct Waitlist w;
    struct Waitlist remaining[100];
    int remainCount = 0, assigned = 0;
    FILE *fp = fopen("waitlist.dat", "rb");
    if (fp == NULL)
        return;
    while (fread(&w, sizeof(w), 1, fp))
    {
        if (!assigned && w.bus_id == busId)
        {
            struct Booking bk;
            generatePNR(bk.pnr);
            strcpy(bk.passenger_username, w.passenger_username);
            strcpy(bk.passenger_name, w.passenger_name);
            strcpy(bk.phone, w.phone);
            bk.age = w.age;
            strcpy(bk.gender, w.gender);
            bk.bus_id = busId;
            bk.seat_no = freedSeat;
            strcpy(bk.journey_date, w.journey_date);
            bk.is_cancelled = 0;
            loadBuses();
            for (int i = 0; i < busCount; i++)
            {
                if (buses[i].busNumber == busId)
                {
                    if (bk.age <=12 )
                        bk.fare_paid = 0.5 * buses[i].fare;
                    else
                        bk.fare_paid = buses[i].fare;
                    buses[i].booked_seats[freedSeat - 1] = 1;
                    break;
                }
            }
            saveBuses();
            FILE *fpBook = fopen("booking.dat", "ab");
            if (fpBook)
            {
                fwrite(&bk, sizeof(bk), 1, fpBook);
                fclose(fpBook);
            }
            printf("\n[WAITLIST] Seat %d auto-assigned to %s  |  PNR: %s\n",
                   freedSeat, w.passenger_name, bk.pnr);
            assigned = 1;
        }
        else
        {
            remaining[remainCount++] = w;
        }
    }
    fclose(fp);
    fp = fopen("waitlist.dat", "wb");
    if (fp)
    {
        fwrite(remaining, sizeof(struct Waitlist), remainCount, fp);
        fclose(fp);
    }
}
void reserveBus()
{
    struct Booking bk;
    FILE *fpBook;
    int busId, found = 0;
    printf("Enter Bus Number: ");
    scanf("%d", &busId);
    getchar();
    loadBuses();
    for (int i = 0; i < busCount; i++)
    {
        if (buses[i].busNumber != busId)
            continue;
        found = 1;
        struct Bus *b = &buses[i];
        int avail = 0;
        for (int j = 0; j < b->total_seats; j++)
            if (!b->booked_seats[j])
                avail++;
        printf("\n========== BUS DETAILS ==========\n");
        printf("Bus     : %d - %s (%s)\n", b->busNumber, b->name, b->type);
        printf("Route   : %s (%02d:%02d)  ->  %s (%02d:%02d)\n",
               b->source, b->dept_time.hrs, b->dept_time.min,
               b->dest, b->arv_time.hrs, b->arv_time.min);
        printf("Fare    : Rs.%.2f\n", b->fare);
        printf("Seats   : %d available / %d total\n", avail, b->total_seats);
        printf("==================================\n");
        printf("Proceed with booking? (Y/N): ");
        char confirm;
        scanf(" %c", &confirm);
        getchar();
        if (confirm != 'Y' && confirm != 'y')
            return;
        int seat = allocateSeat(b);
        if (seat == -1)
        {
            int full = 1;
            for (int j = 0; j < b->total_seats; j++)
                if (!b->booked_seats[j])
                {
                    full = 0;
                    break;
                }
            if (full)
            {
                printf("Bus is fully booked.\n");
                printf("Add yourself to the waitlist? (Y/N): ");
                char wc;
                scanf(" %c", &wc);
                getchar();
                if (wc == 'Y' || wc == 'y')
                    addToWaitlist(busId);
            }
            return;
        }
        generatePNR(bk.pnr);
        strcpy(bk.passenger_username, Username);
        while (1)
        {
            printf("Passenger Name: ");
            gets(bk.passenger_name);
            if (isValidName(bk.passenger_name))
                break;
            printf("Invalid passenger name!\n");
        }
        while (1)
        {
            printf("Phone (10 digits): ");
            gets(bk.phone);
            if (isValidPhone(bk.phone))
                break;
            printf("Invalid phone number!\n");
        }
        while (1)
        {
            printf("Age: ");
            scanf("%d", &bk.age);
            if (bk.age >= 5)
                break;
            printf("Invalid age entered. Try again!\n");
        }
        getchar();
        while(1)
        {
            printf("Gender (m/f/o): ");
            gets(bk.gender);
            if(isValidGender(bk.gender))
                break;
            printf("Invalid Gender!\n");
        }
        while (1)
        {
            printf("Journey Date (DD/MM/YYYY): ");
            gets(bk.journey_date);
            if (isValidDate(bk.journey_date))
                break;
            printf("Invalid date! Use DD/MM/YYYY with a future date.\n");
        }
        bk.bus_id = busId;
        bk.seat_no = seat;
        if (bk.age <= 12 )
        {
            bk.fare_paid = 0.5 * b->fare;
            printf("50%% off for children below the age 12.\n");   
        }
        else
            bk.fare_paid = b->fare;
        bk.is_cancelled = 0;
        fpBook = fopen("booking.dat", "ab");
        if (fpBook == NULL)
        {
            printf("Error opening booking file!\n");
            return;
        }
        fwrite(&bk, sizeof(bk), 1, fpBook);
        fclose(fpBook);
        saveBuses();
        printf("\nBooking Successful!\n");
        printf("PNR: %s  |  Seat: %d\n", bk.pnr, seat);
        return;
    }
    if (!found)
        printf("Bus not found!\n");
}
void checkReservation()
{
    struct Booking bk;
    FILE *fp;
    char pnr[20];
    int found = 0;
    printf("Enter PNR: ");
    scanf("%s", pnr);
    getchar();
    fp = fopen("booking.dat", "rb");
    if (fp == NULL)
    {
        printf("No bookings found!\n");
        return;
    }
    while (fread(&bk, sizeof(bk), 1, fp))
    {
        if (strcmp(bk.pnr, pnr) == 0)
        {
            found = 1;
            printf("\n---------------------------------\n");
            printf("          BUS TICKET             \n");
            printf("---------------------------------\n");
            printf("PNR      : %s\n", bk.pnr);
            printf("Passenger: %s\n", bk.passenger_name);
            printf("Bus ID   : %d\n", bk.bus_id);
            printf("Seat     : %d\n", bk.seat_no);
            printf("Date     : %s\n", bk.journey_date);
            printf("Fare     : Rs.%.2f\n", bk.fare_paid);
            printf("Status   : %s\n", bk.is_cancelled ? "CANCELLED" : "CONFIRMED");
            printf("---------------------------------\n");
            fclose(fp);
            return;
        }
    }
    fclose(fp);
    if (!found)
        printf("PNR not found!\n");
}
void cancelReservation()
{
    struct Booking bk;
    FILE *fp, *temp;
    char pnr[20];
    int found = 0;
    printf("Enter PNR: ");
    scanf("%s", pnr);
    getchar();
    printf("Are you sure you want to cancel %s? (Y/N): ", pnr);
    char confirm;
    scanf(" %c", &confirm);
    getchar();
    if (confirm != 'Y' && confirm != 'y')
    {
        printf("Cancellation aborted.\n");
        return;
    }
    fp = fopen("booking.dat", "rb");
    temp = fopen("temp.dat", "wb");
    if (fp == NULL || temp == NULL)
    {
        printf("Error opening booking file!\n");
        if (fp)
            fclose(fp);
        if (temp)
            fclose(temp);
        return;
    }
    while (fread(&bk, sizeof(bk), 1, fp))
    {
        if (strcmp(bk.pnr, pnr) == 0 && !bk.is_cancelled)
        {
            bk.is_cancelled = 1;
            found = 1;
            printf("Booking cancelled.\n");
            loadBuses();
            for (int i = 0; i < busCount; i++)
            {
                if (buses[i].busNumber == bk.bus_id)
                {
                    buses[i].booked_seats[bk.seat_no - 1] = 0;
                    break;
                }
            }
            saveBuses();
            processWaitlist(bk.bus_id, bk.seat_no);
        }
        fwrite(&bk, sizeof(bk), 1, temp);
    }
    fclose(fp);
    fclose(temp);
    remove("booking.dat");
    rename("temp.dat", "booking.dat");
    if (!found)
        printf("PNR not found or already cancelled.\n");
}
void checkSeats()
{
    int busId;
    printf("Enter Bus Number: ");
    scanf("%d", &busId);
    getchar();
    loadBuses();
    for (int i = 0; i < busCount; i++)
    {
        if (buses[i].busNumber == busId)
        {
            struct Bus *b = &buses[i];
            int free = 0, booked = 0;
            printf("\nSeat Status - Bus %d (%s):\n", b->busNumber, b->name);
            for (int j = 0; j < b->total_seats; j++)
            {
                printf("%2d:%-8s", j + 1, b->booked_seats[j] ? "Booked" : "Free");
                if ((j + 1) % 4 == 0)
                    printf("\n");
                if (b->booked_seats[j])
                    booked++;
                else
                    free++;
            }
            printf("\nFree: %d  |  Booked: %d  |  Total: %d\n",
                   free, booked, b->total_seats);
            return;
        }
    }
    printf("Bus not found!\n");
}
void changeSeat()
{
    struct Booking bk;
    FILE *fpBook, *tempBook;
    char pnr[20];
    int newSeat, found = 0;
    printf("Enter PNR: ");
    scanf("%s", pnr);
    getchar();
    fpBook = fopen("booking.dat", "rb");
    tempBook = fopen("temp.dat", "wb");
    if (fpBook == NULL || tempBook == NULL)
    {
        printf("Error opening booking file!\n");
        if (fpBook)
            fclose(fpBook);
        if (tempBook)
            fclose(tempBook);
        return;
    }
    while (fread(&bk, sizeof(bk), 1, fpBook))
    {
        if (strcmp(bk.pnr, pnr) == 0 && !bk.is_cancelled)
        {
            found = 1;
            printf("Current Seat: %d\nEnter New Seat Number: ", bk.seat_no);
            scanf("%d", &newSeat);
            getchar();
            loadBuses();
            int seatUpdated = 0;
            for (int i = 0; i < busCount; i++)
            {
                if (buses[i].busNumber == bk.bus_id)
                {
                    struct Bus *b = &buses[i];
                    if (newSeat < 1 || newSeat > b->total_seats)
                    {
                        printf("Invalid seat number!\n");
                    }
                    else if (b->booked_seats[newSeat - 1])
                    {
                        printf("Seat already booked!\n");
                    }
                    else
                    {
                        b->booked_seats[bk.seat_no - 1] = 0;
                        b->booked_seats[newSeat - 1] = 1;
                        bk.seat_no = newSeat;
                        seatUpdated = 1;
                        printf("Seat changed successfully! New Seat: %d\n", newSeat);
                    }
                    break;
                }
            }
            if (seatUpdated)
                saveBuses();
        }
        fwrite(&bk, sizeof(bk), 1, tempBook);
    }
    fclose(fpBook);
    fclose(tempBook);
    remove("booking.dat");
    rename("temp.dat", "booking.dat");
    if (!found)
        printf("PNR not found or booking cancelled!\n");
}





















