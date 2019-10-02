: پس از اطمینان از اتصال موفقیت آمیز گیم سرویس ، می توانید از توابع زیر استفاده کنید
<br><br>
**توجه : تمامی اطلاعات توابع در شنوده توضیح داده شده در بخش راه اندازی بازگزداننده می شوند**
<br><br>
```c#

   FiroozehGameService.Instance.GSLive.RealTime.CreateRoom(GSLiveOption.CreateRoomOption option);
   FiroozehGameService.Instance.GSLive.RealTime.AutoMatch(GSLiveOption.AutoMatchOption option);

   FiroozehGameService.Instance.GSLive.RealTime.JoinRoom(string roomId);
   FiroozehGameService.Instance.GSLive.RealTime.LeaveRoom();

   FiroozehGameService.Instance.GSLive.RealTime.GetAvailableRooms(string role);
   FiroozehGameService.Instance.GSLive.RealTime.GetRoomPlayersDetail();


   FiroozehGameService.Instance.GSLive.RealTime.SendPublicMessage(string data);
   FiroozehGameService.Instance.GSLive.RealTime.SendPrivateMessage(string receiverId , string data);

```

### توضیح توابع بالا:
<br>

**1 - CreateRoom**

```c#
 ‍   FiroozehGameService.Instance.GSLive.RealTime.CreateRoom(GSLiveOption.CreateRoomOption option);
```
  برای ایجاد یک اتاق بازی جدید این تابع را صدا بزنید

<br>

**متغیر ها:**
   * option : اطلاعات ساخت یک اتاق بازی جدید مانند نام ، حداکثر و حداقل تعداد بازیکنان ، قانون اتاق و خصوصی بودن اتاق را در این بخش تایین می کنید 

------


**2 - AutoMatch**

```c#
    FiroozehGameService.Instance.GSLive.RealTime.AutoMatch(GSLiveOption.AutoMatchOption option);
```
  برای ایجاد یک بازی تصادفی جدید این تابع را صدا بزنید

<br>

**متغیر ها:**
   * option : اطلاعات ایجاد یک بازی تصادفی مانند حداکثر و حداقل تعداد بازیکنان ، قانون اتاق بازی را در این بخش تایین می کنید 

------


**3 - JoinRoom**

```c#
    FiroozehGameService.Instance.GSLive.RealTime.JoinRoom(string roomId);
```
  برای عضو شدن در یک اتاق بازی ، این تابع را صدا بزنید

<br>

**متغیر ها:**
   * roomId : آیدی اتاق بازی مورد نظر

<br>

**توجه: برای دریافت آیدی اتاق بازی مورد نظر،از تابع شماره **۵** استفاده کنید**

------

**4 - LeaveRoom**

```c#
    FiroozehGameService.Instance.GSLive.RealTime.LeaveRoom();
```
  برای ترک کردن اتاق بازی فعلی ، این تابع را صدا بزنید

------

**5 - GetAvailableRooms**

```c#
    FiroozehGameService.Instance.GSLive.RealTime.GetAvailableRooms(string role);
```
  برای جستحوی اتاق های بازی با یک قانون خاص ، این تابع را صدا بزنید

<br>

**متغیر ها:**
   * role : قانون مورد نظر

------

**6 - GetRoomPlayersDetail**

```c#
   FiroozehGameService.Instance.GSLive.RealTime.GetRoomPlayersDetail();
```
  برای دریافت اطلاعات بازیکنان اتاق بازی فعلی ، این تابع را صدا بزنید

------

**7 - SendPublicMessage**

```c#
   FiroozehGameService.Instance.GSLive.RealTime.SendPublicMessage(string data);
```
  برای ارسال پیام به تمامی بازکنان در اتاق بازی ، این تابع را صدا بزنید

<br>

**متغیر ها:**
   * data : پیام مورد نظر

------


**8 - SendPrivateMessage**

```c#
   FiroozehGameService.Instance.GSLive.RealTime.SendPrivateMessage(string receiverId , string data);
```
  برای ارسال پیام به یکی از بازکنان در اتاق بازی ، این تابع را صدا بزنید

<br>

**متغیر ها:**
   * receiverId : آیدی بازیکن مورد نظر
   * data : پیام مورد نظر

<br>

**توجه: برای دریافت آیدی بازکنان در اتاق ،از تابع شماره ۶ استفاده کنید**



