**SchedulerDriver**      
-- ProcessQueue    
++ main()    
-- ResverationRequest strToRequest(String input)    

**Aircraft**     
++ Aircraft(int numFirstClass, int numBusinessClass, int numEcoClass)
-- int firstClassSeats
-- int firstClassSeatsFilled    
-- int businessClassSeats    
-- int businessClassSeatsFilled      
-- int ecoClassSeatsFilled   
++ bool reserve(emum SeatType)    
++ void cancel(emum SeatType)     
++ enum SeatType { FirstClass, BusinessClass, EcomonyClass }

**ReservationRequest**  
++ int id    
++ enum RequestType    
++ enum SeatType class     
++ int arriveTime   
++ int amountRequested

**RequestQueue**    
NOT SURE WHAT GOES IN HERE YET!
++ addRequest(ReservationRequest)    
--queue (ReservationRequest)

