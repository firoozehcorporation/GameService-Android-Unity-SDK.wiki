
پس از اطمینان از اتصال موفقیت آمیز گیم سرویس ، برای راه اندازی سیستم بلادرنگ کافیست 
 تابع شنونده آن را مقدار دهی کنید 

```c#
FiroozehGameService.Instance.GSLive.RealTime.SetGSLiveListener(IGSLiveListener listener);

```

**IGSLiveListener متغیر های :**

```c#

        void OnCreate (RoomData room);

        void OnJoin (JoinData joinData , JoinType type);

        void OnMessageReceive (Message message , MessageType type);

        void OnLeave (Leave leave);

        void OnAvailableRooms(List<Room> rooms);

        void OnAvailablePlayerForAutoMatch(List<User> players);

        void OnRoomPlayersDetail(List<User> players);

        void OnSuccess ();

        void OnError (string error);
```

 ------

**توضیح توابع بالا :**

**1 - OnCreate**

```c#
 ‍   void OnCreate (RoomData room);
```
این تابع درصورت ساخت یک اتاق جدید توسط شما صدا می خورد

------

**2 - OnJoin**

```c#
   void OnJoin (JoinData joinData , JoinType type);
```
درصورتی که یکی از بازیکنان عضو اتاق شود این تابع با اطلاعات بازیکن جدید صدا می خورد

**متغیر ها:**
   * joinData : اطلاعات مربوط به بازیکن جدید
   * type : باشد Normal یا AutoMatch نوع اضافه شدن بازیکن جدید که می تواند به صورت

------

**3 - OnMessageReceive**

```c#
    void OnMessageReceive (Message message , MessageType type);
```
درصورتی که یکی از بازیکنان اطلاعاتی را در داخل اتاق ارسال کند ، این تابع صدا می خورد

**متغیر ها:**
   * message : اطلاعات مربوط به پیام ارسال شده
   * type : باشد Private یا Public نوع پبام ارسال شده که می تواند به صورت

------

**4 - OnLeave**

```c#
    void OnLeave (Leave leave);
```
درصورتی که یکی از بازیکنان اتاق را ترک کند ، این تابع صدا می خورد

**متغیر ها:**
   * leave : اطلاعات مربوط به بازیکنی که اتاق را ترک کرده است

------

**5 - OnAvailableRooms**

```c#
    void OnAvailableRooms(List<Room> rooms);
```
.درصورتی که شما درخواست جستجوی اتاق هایی را با یک قانون خاص بدهید ، این تابع صدا می خورد
(برای درک بهتر این تابع ، متد های بخش بلادرنگ را بررسی کنید)

**متغیر ها:**
   * rooms : لیستی از اتاق ها با قانون داده شده

------

**6 - OnAvailablePlayerForAutoMatch**

```c#
     void OnAvailablePlayerForAutoMatch(List<User> players);
```
 را بدهید ، اگر بازیکن جدید پیدا شود این لیست بروز می شود AutoMatch درصورتی که شما درخواست یک بازی  
(برای درک بهتر این تابع ، متد های بخش بلادرنگ را بررسی کنید)

**متغیر ها:**
   * players : لیستی از بازیکنان 

------


**7 - OnRoomPlayersDetail**

```c#
     void OnRoomPlayersDetail(List<User> players);
```
.درصورتی که شما درخواست اطلاعات بازیکنان اتاق را بدهید ، این تابع صدا می خورد
(برای درک بهتر این تابع ، متد های بخش بلادرنگ را بررسی کنید)

**متغیر ها:**
   * players :  لیست بازیکنان اتاق

------

**8 - OnSuccess**

```c#
     void OnSuccess ();
```
.درصورتی که فرایند ساخت اتاق به درستی انجام شود ، این تابع صدا می خورد

------

**9 - OnError**

```c#
    void OnError (string error);
```
.درصورتی که خطایی رخ بدهد ، این تابع صدا می خورد



‍‍‍
