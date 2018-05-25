If you were to fetch the global Hive statistics (e.g, the player count), you would need to use the `Server` object.  
You can instantiate it directly:  

Java
```java
Server s = new Server();
```
Kotlin
```kotlin
val s = Server()
```
Then we can fetch the player count with `.getPlayerCount();` (Java) or `.playerCount` (Kotlin).

## Staff API
You can get the current staff members with the `getStaffMembers` method.  
This will return a `Map<Integer, String[]>` containing the UUIDs of the members, mapped by rank.  
Human-friendly indexes can be found in the `StaffIndex` enum.

For example, if you were to fetch how many developers are currently in the team, you would do:  

Java
```java
Server s = new Server();
Map<Integer, String[]> staff = s.getStaffMembers();
String[] developers = staff.get(StaffIndex.DEVELOPER.getIndex());
System.out.println(developers.length);
```
Kotlin
```kotlin
val s = Server()
val staff = s.staffMembers
val developers = staff[StaffIndex.DEVELOPER.index]
println(developers?.size)
```