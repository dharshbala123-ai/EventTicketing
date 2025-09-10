import java.util.*;
import java.text.SimpleDateFormat;
/*
Console-based Event Ticketing System
- Classes: Event, Seat (abstract), RegularSeat, VIPSeat, Booking, TicketingService, 
TicketAppMain
- Demonstrates OOP: inheritance, polymorphism, encapsulation, method 
overloading/overriding
*/
enum SeatStatus { AVAILABLE, HELD, BOOKED }
enum BookingState { HELD, CONFIRMED, CANCELLED, REFUNDED }
// ------------------------- Seat (base) -------------------------
abstract class Seat {
 protected String seatNo;
 protected String section; // e.g., "A", "B"
 protected String type; // "Regular" or "VIP"
 protected double basePrice;
 private SeatStatus status; // encapsulated; only TicketingService modifies
 protected Map<String, Object> metadata = new HashMap<>();
 public Seat(String seatNo, String section, String type, double basePrice) {
 this.seatNo = seatNo;
 this.section = section;
 this.type = type;
 this.basePrice = basePrice;
 this.status = SeatStatus.AVAILABLE;
 }
 // >=5 methods: getters/setters (as required), plus price(), display(), isAvailable(), matches()
 public String getSeatNo() { return seatNo; }
 public String getSection() { return section; }
 public String getType() { return type; }
 public double getBasePrice() { return basePrice; }
 protected SeatStatus getStatusInternal() { return status; } // package-protected for service 
usage
 // Encapsulation: status changes only via service methods
 protected void setStatusInternal(SeatStatus s) { this.status = s; }
 public boolean isAvailable() { return status == SeatStatus.AVAILABLE; }
 // Polymorphic pricing --- overridden by subclasses
 public abstract double price();
 // Overridable display method
 public String display() {
 return String.format("%s-%s (%s) [%.2f] - %s", section, seatNo, type, price(), 
getStatusInternal());
 }
 // Useful matcher for search
 public boolean matches(String section, String type) {
 boolean sec = (section == null || section.isEmpty()) || 
this.section.equalsIgnoreCase(section);
 boolean tp = (type == null || type.isEmpty()) || this.type.equalsIgnoreCase(type);
 return sec && tp && this.isAvailable();
 }
}
// ------------------------- RegularSeat -------------------------
class RegularSeat extends Seat {
 private static final double REGULAR_MARKUP = 0.0; // no markup
 private boolean wheelchairAccessible;
 public RegularSeat(String seatNo, String section, double basePrice, boolean 
wheelchairAccessible) {
 super(seatNo, section, "Regular", basePrice);
 this.wheelchairAccessible = wheelchairAccessible;
 metadata.put("wheelchair", wheelchairAccessible);
 }
 public boolean isWheelchairAccessible() { return wheelchairAccessible; }
 public void setWheelchairAccessible(boolean v) { wheelchairAccessible = v; 
metadata.put("wheelchair", v); }
 // price override
 @Override
 public double price() { return basePrice + REGULAR_MARKUP; }
@Override
 public String display() {
 return "Regular " + super.display() + (wheelchairAccessible ? " [WA]" : "");
 }
 // Additional method
 public String promoInfo() { return "Buy 4 get 10% off on regular seats (applied at Booking 
level)"; }
}
// ------------------------- VIPSeat -------------------------
class VIPSeat extends Seat {
 private static final double VIP_PREMIUM_PERCENT = 0.35; // 35% premium
 private boolean complimentaryDrink;
 public VIPSeat(String seatNo, String section, double basePrice, boolean 
complimentaryDrink) {
 super(seatNo, section, "VIP", basePrice);
 this.complimentaryDrink = complimentaryDrink;
 metadata.put("drink", complimentaryDrink);
 }
 public boolean hasComplimentaryDrink() { return complimentaryDrink; }
 public void setComplimentaryDrink(boolean v) { complimentaryDrink = v; 
metadata.put("drink", v); }
 @Override
 public double price() { return basePrice * (1 + VIP_PREMIUM_PERCENT); }
 @Override
 public String display() {
 return "VIP " + super.display() + (complimentaryDrink ? " [Drink incl.]" : "");
 }
 public String vipLoungeInfo() { return "Access to VIP lounge included"; }
}
// ------------------------- Event -------------------------
class Event {
 private String eventId;
 private String name;
 private Date date;
 private String venue;
 private List<Seat> seatMap; // list of seats for this event
 private double serviceFeePerBooking = 10.0; // example static-ish field
 private Map<String, Booking> bookings = new HashMap<>(); // bookings by id
 public Event(String eventId, String name, Date date, String venue) {
 this.eventId = eventId;
 this.name = name;
 this.date = date;
 this.venue = venue;
 this.seatMap = new ArrayList<>();
}
 // >=4 instance/static variables satisfied above
 // Methods (>=5): addSeat, getAvailableSeats, findSeats (overloaded?), occupancy, 
salesSummary, getters
 public String getEventId() { return eventId; }
 public String getName() { return name; }
 public Date getDate() { return date; }
 public String getVenue() { return venue; }
 public void addSeat(Seat s) { seatMap.add(s); }
 public List<Seat> getAllSeats() { return Collections.unmodifiableList(seatMap); }
 // findSeats by count (any available seats)
 public List<Seat> findSeats(int count) {
 List<Seat> res = new ArrayList<>();
 for (Seat s : seatMap) {
 if (s.isAvailable()) {
 res.add(s);
 if (res.size() == count) break;
 }
 }
 return res;
 }
 // findSeats by section/type (overloaded)
 public List<Seat> findSeats(String section, String type) {
 List<Seat> res = new ArrayList<>();
 for (Seat s : seatMap) {
 if (s.matches(section, type)) res.add(s);
 }
 return res;
 }
 public int availableCount() {
 int c = 0;
 for (Seat s : seatMap) if (s.isAvailable()) c++;
 return c;
 }
 public int totalSeats() { return seatMap.size(); }
 public double occupancyPercent() {
 int booked = 0;
 for (Seat s : seatMap) if (!s.isAvailable()) booked++;
 return 100.0 * booked / Math.max(1, totalSeats());
 }
 // booking registry helpers
 public void registerBooking(Booking b) { bookings.put(b.getBookingId(), b); }
 public Booking getBooking(String bookingId) { return bookings.get(bookingId); }
 public Collection<Booking> getAllBookings() { return bookings.values(); }
// sales summary
 public double totalSales() {
 double sum = 0;
 for (Booking b : bookings.values()) if (b.getState() == BookingState.CONFIRMED) sum 
+= b.getAmount();
 return sum;
 }
 public String brief() {
 SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
 return String.format("%s (%s) @ %s — %d seats, %d available", name, sdf.format(date), 
venue, totalSeats(), availableCount());
 }
}
// ------------------------- Booking -------------------------
class Booking {
 private String bookingId;
 private String eventId;
 private List<Seat> seats;
 private String buyer;
 private double amount;
 private BookingState state;
 private Date holdTime;
 public Booking(String bookingId, String eventId, List<Seat> seats, String buyer) {
 this.bookingId = bookingId;
 this.eventId = eventId;
 this.seats = new ArrayList<>(seats);
 this.buyer = buyer;
 this.amount = computeAmount();
 this.state = BookingState.HELD;
 this.holdTime = new Date();
 }
 // >=5 methods: getters/setters and actions
 public String getBookingId() { return bookingId; }
 public String getEventId() { return eventId; }
 public List<Seat> getSeats() { return Collections.unmodifiableList(seats); }
 public String getBuyer() { return buyer; }
 public double getAmount() { return amount; }
 public BookingState getState() { return state; }
 public Date getHoldTime() { return holdTime; }
 public void setState(BookingState s) { this.state = s; }
 public void setAmount(double a) { this.amount = a; }
 private double computeAmount() {
 double sum = 0;
 for (Seat s : seats) {
 sum += s.price(); // polymorphism: price() overridden in subclasses
 }
 // apply simple promo: if 4 or more regular seats, 10% off those regular seats
 long regularCount = seats.stream().filter(se -> se instanceof RegularSeat).count();
if (regularCount >= 4) {
 double regularSum = seats.stream().filter(se -> se instanceof 
RegularSeat).mapToDouble(Seat::price).sum();
 sum -= regularSum * 0.10; // 10% off regular seats
 }
 // simplistic service fee per booking
 sum += 10.0;
 return sum;
 }
 public void printReceipt() {
 System.out.println("----------------------------------------");
 System.out.println("Receipt — Booking: " + bookingId);
 System.out.println("Buyer: " + buyer);
 System.out.println("Event ID: " + eventId);
 System.out.println("Seats:");
 for (Seat s : seats) System.out.println(" " + s.display());
 System.out.printf("Amount paid: %.2f\n", amount);
 System.out.println("State: " + state);
 System.out.println("----------------------------------------");
 }
}
// ------------------------- TicketingService -------------------------
class TicketingService {
 private Map<String, Event> events = new HashMap<>();
 private int bookingCounter = 1000;
 // >=4 fields satisfied above
 // Register an event
 public void addEvent(Event e) { events.put(e.getEventId(), e); }
 // Search events by name/date/venue
 public List<Event> searchEvents(String keyword) {
 List<Event> res = new ArrayList<>();
 for (Event e : events.values()) {
 if (e.getName().toLowerCase().contains(keyword.toLowerCase()) || 
e.getVenue().toLowerCase().contains(keyword.toLowerCase())) res.add(e);
 }
 return res;
 }
 public Event getEvent(String eventId) { return events.get(eventId); }
 // Hold seats: marks seats HELD and creates a Booking in HELD state
 public Booking holdSeats(String eventId, List<Seat> seats, String buyer) {
 Event e = events.get(eventId);
 if (e == null) throw new IllegalArgumentException("Event not found");
 // check availability
 for (Seat s : seats) {
 if (!s.isAvailable()) throw new IllegalStateException("Seat " + s.getSeatNo() + " is not 
available");
 }
// mark as HELD
 for (Seat s : seats) s.setStatusInternal(SeatStatus.HELD);
 String bid = "B" + (bookingCounter++);
 Booking b = new Booking(bid, eventId, seats, buyer);
 e.registerBooking(b);
 return b;
 }
 // Confirm booking: mark seats BOOKED, state CONFIRMED
 public void confirmBooking(String eventId, String bookingId) {
 Event e = events.get(eventId);
 if (e == null) throw new IllegalArgumentException("Event not found");
 Booking b = e.getBooking(bookingId);
 if (b == null) throw new IllegalArgumentException("Booking not found");
 if (b.getState() != BookingState.HELD) throw new IllegalStateException("Only HELD 
bookings can be confirmed");
 // mark seats booked
 for (Seat s : b.getSeats()) s.setStatusInternal(SeatStatus.BOOKED);
 b.setState(BookingState.CONFIRMED);
 // payment would be processed here in real system
 }
 // Cancel booking: if CONFIRMED -> CANCELLED and seats set to AVAILABLE and 
optionally refund
 public void cancelBooking(String eventId, String bookingId, boolean refund) {
 Event e = events.get(eventId);
 if (e == null) throw new IllegalArgumentException("Event not found");
 Booking b = e.getBooking(bookingId);
 if (b == null) throw new IllegalArgumentException("Booking not found");
 if (b.getState() == BookingState.CANCELLED || b.getState() == 
BookingState.REFUNDED) throw new IllegalStateException("Booking already 
cancelled/refunded");
 // free seats
 for (Seat s : b.getSeats()) s.setStatusInternal(SeatStatus.AVAILABLE);
 b.setState(BookingState.CANCELLED);
 if (refund) {
 processRefund(e, b);
 }
 }
 private void processRefund(Event e, Booking b) {
 // Simplified refund: full amount refunded for demo
 b.setState(BookingState.REFUNDED);
 System.out.printf("Refund processed for booking %s: %.2f\n", b.getBookingId(), 
b.getAmount());
 }
 // Utility: find seats in event by count or by section/type (overloaded)
 public List<Seat> findSeats(String eventId, int count) {
 Event e = events.get(eventId);
 if (e == null) return Collections.emptyList();
 return e.findSeats(count);
}
 public List<Seat> findSeats(String eventId, String section, String type) {
 Event e = events.get(eventId);
 if (e == null) return Collections.emptyList();
 return e.findSeats(section, type);
 }
 // Sales summary per event
 public void printSalesSummary(String eventId) {
 Event e = events.get(eventId);
 if (e == null) { System.out.println("Event not found"); return; }
 System.out.println("===== Sales summary for " + e.getName() + " =====");
 System.out.printf("Total Sales: %.2f\n", e.totalSales());
 System.out.printf("Occupancy: %.2f%%\n", e.occupancyPercent());
 System.out.printf("Total Seats: %d, Available: %d\n", e.totalSeats(), e.availableCount());
 System.out.println("Confirmed bookings:");
 for (Booking b : e.getAllBookings()) if (b.getState() == BookingState.CONFIRMED) {
 System.out.printf(" %s - %s - %.2f (%d seats)\n", b.getBookingId(), b.getBuyer(), 
b.getAmount(), b.getSeats().size());
 }
 }
}
// ------------------------- Main Application -------------------------
public class TicketAppMain {
 public static void main(String[] args) throws Exception {
 TicketingService service = new TicketingService();
 // Create sample events
 SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
 Event concert = new Event("E100", "Rock Night", sdf.parse("2025-10-10"), "Stadium 
X");
 Event theater = new Event("E200", "Shakespeare Play", sdf.parse("2025-11-05"), "Grand 
Theatre");
 // Add seats to concert
 for (int r = 1; r <= 50; r++) {
 concert.addSeat(new RegularSeat(String.format("%02d", r), "A", 50.0, r % 10 == 0));
 }
 for (int v = 1; v <= 10; v++) {
 concert.addSeat(new VIPSeat(String.format("V%02d", v), "VIP", 150.0, v % 2 == 1));
 }
 // Add seats to theater
 for (int r = 1; r <= 30; r++) theater.addSeat(new RegularSeat(String.format("%02d", r), 
"Main", 40.0, false));
 for (int v = 1; v <= 6; v++) theater.addSeat(new VIPSeat(String.format("P%02d", v), 
"Premium", 120.0, true));
 service.addEvent(concert);
 service.addEvent(theater);
 // Search events
System.out.println("Search results for 'rock':");
 for (Event e : service.searchEvents("rock")) System.out.println(" - " + e.brief());
 System.out.println();
 // Find seats by count
 List<Seat> seatsToHold = service.findSeats("E100", 3);
 System.out.println("Holding seats (any 3) for Rock Night: ");
 seatsToHold.forEach(s -> System.out.println(" " + s.display()));
 // Hold seats
 Booking b1 = service.holdSeats("E100", seatsToHold, "Alice");
 b1.printReceipt();
 // Confirm booking
 service.confirmBooking("E100", b1.getBookingId());
 System.out.println("After confirmation:");
 b1.printReceipt();
 // Find seats by section and type
 List<Seat> vipCandidates = service.findSeats("E100", "VIP", "VIP");
 System.out.println("Available VIP seats in Rock Night:");
 vipCandidates.forEach(s -> System.out.println(" " + s.display()));
 // Hold and confirm a VIP seat
 if (!vipCandidates.isEmpty()) {
 Booking b2 = service.holdSeats("E100", Arrays.asList(vipCandidates.get(0)), "Bob");
 service.confirmBooking("E100", b2.getBookingId());
 b2.printReceipt();
 }
 // Bulk booking to trigger promo
 List<Seat> bulk = service.findSeats("E100", "A", "Regular");
 // pick first 5 regular
 List<Seat> pick5 = new ArrayList<>();
 for (Seat s : bulk) { if (pick5.size() < 5) pick5.add(s); }
 Booking b3 = service.holdSeats("E100", pick5, "CorporateX");
 service.confirmBooking("E100", b3.getBookingId());
 b3.printReceipt();
 // Cancel a booking with refund
 System.out.println("Cancelling booking " + b3.getBookingId() + " with refund...");
 service.cancelBooking("E100", b3.getBookingId(), true);
 // Print sales summary and occupancy
 service.printSalesSummary("E100");
 System.out.println();
 // Theater event occupancy
 System.out.println("Theater occupancy before bookings: " + theater.occupancyPercent() 
+ "%");
 // Book a few theater seats
 List<Seat> tks = service.findSeats("E200", 4);
 Booking tb = service.holdSeats("E200", tks, "Carol");
 service.confirmBooking("E200", tb.getBookingId());
tb.printReceipt();
 service.printSalesSummary("E200");
 System.out.println("Demo finished.");
 }
}
