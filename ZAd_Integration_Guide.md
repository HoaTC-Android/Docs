# 📚 TÀI LIỆU HƯỚNG DẪN TÍCH HỢP ZAD SDK

**Architecture SDK:**

* Tất cả logic trạng thái, cache, load song song/tuần tự, Retry, destroy theo vòng đời màn → xử lý ở
  SDK.
* Chuẩn hóa state cho mọi định dạng ad (init, loading, loaded, fail) để tránh conflict.
* App chỉ dùng API (init, load, show theo placement) và nhận callback để cập nhật UI (shimmer,
  dialog loading, content cũ/mới).
* Load Ad vào Cache trước -> Gọi Show từ Cache, hoặc load and show -> Callbacks -> Xóa
  Cache (Destroy) khi không dùng.

---

## PHẦN 1: CORE CONCEPTS

### 1.1. Placement 

`String` , định danh vị trí quảng cáo (Ví dụ: `"Language"`, `"Onboarding "`,
`"Inter_all"`). SDK dùng `placement` làm **Key** để quản lý cache, tracking.

### 1.2. Load Strategies

SDK hỗ trợ 3 case load ad:

* **Single (1 Unit):** Chỉ sử dụng 1 Ad ID duy nhất.
* **Parallel (Song song - 4 Units):** Gọi đồng thời 4 Ad IDs (`High 1`, `High 2`, `High 3`,
  `Normal`). Show theo thứ tự ưu tiên (`High 1`, `High 2`, `High 3`,
  `Normal`).
* **Sequential (Tuần tự - 2 Units):** Gọi ID `High` trước kèm theo một khoảng `timeOut`. Nếu hết
  thời gian timeout hoặc bị lỗi, gọi tiếp ID `Normal`.  Show theo thứ tự ưu tiên (`High 1`,`Normal`).

### 1.3. ZAdCallback

Trên App dùng interface `ZAdCallback` để lắng nghe các sự kiện của Ads,1 Số CallBack Quan trọng :

* **`onNextAction()`**: Flow tiếp theo của App
* **`onAdFailedToShow()`**: Khi show ad nhưng bị fail(Flow tiếp theo của App).
* **`onAdImpression()`**: Quảng cáo hiển thị thành công.

*(Dành riêng cho Rewarded Ads):*

* **`onUserEarnedReward(rewardItem)`**: Được gọi khi user xem đủ thời lượng và đủ điều kiện nhận
  thưởng.
* **`onRewardedAdClosed()`**: Rewarded bị đóng.
* **`onRewardedAdFailedToShow()`**: Rewarded gọi show nhưng bị lỗi.

---

## PHẦN 2: INTERSTITIAL ADS

### 2.1. Single (1 Unit)

Dùng cho 1 ID.

* **Load vào Cache:**

```java
ZAd.getInstance().loadSingleInterAdToCache(context, idAd, placement, zAdCallback);
```

* **Show từ Cache:**

```java
// isReloadAds (Boolean): Nếu true, SDK tự động gọi load lại Ad mới vào cache trong các trường hợp: user đóng ad (onAdClosed), show ad bị lỗi (onAdFailedToShow), hoặc gọi lệnh show nhưng cache miss.
ZAd.getInstance().showSingleInterAdFromCache(context, placement, zAdCallback, isReloadAds);
```
* **Cache:** `isSingleInterAdLoaded(placement)` (`true` Ad ready).

### 2.2. Parallel (4 Units Song song)

* **Load vào Cache:**

```java
ZAd.getInstance().loadParallelInterAdsToCache(context, placement, idHigh1, idHigh2, idHigh3, idNormal, zAdCallback);
```

* **Show từ Cache:**

```java
// isReloadAds (Boolean): Nếu true, SDK tự động gọi load lại Ad mới vào cache trong các trường hợp: user đóng ad (onAdClosed), show ad bị lỗi (onAdFailedToShow), hoặc gọi lệnh show nhưng cache miss.
ZAd.getInstance().showParallelInterAdsFromCache(context, placement, zAdCallback, isReloadAds);
```
* **Cache:** `isPriorityInterAdLoaded(placement)` (`true` có ít nhất 1 Ad ready).

### 2.3. Sequential (2 Units Tuần tự)

* **Load vào Cache:**

```java
// timeOut (Long): Thời gian chờ tối đa cho ID High (tính bằng milliseconds).
ZAd.getInstance().loadSequentialInterAdsToCache(context, placement, idHigh, idNormal, timeOut, zAdCallback);
```

* **Show từ Cache:**

```java
// isReloadAds (Boolean): Nếu true, SDK tự động gọi load lại Ad mới vào cache trong các trường hợp: user đóng ad (onAdClosed), show ad bị lỗi (onAdFailedToShow), hoặc gọi lệnh show nhưng cache miss.
ZAd.getInstance().showSequentialInterAdsFromCache(context, placement, zAdCallback, isReloadAds);
```

* **Cache:** `isPriorityInterAdLoaded(placement)` (`true` có ít nhất 1 Ad ready).

### 2.4. Splash Interstitial

**Parameters Detail:**
* `timeMinDelay` (Long): Thời gian tối thiểu (milliseconds) hiển thị màn Splash trước khi show Ad.
* `timeOutTotal` (Long): Thời gian chờ tối đa (milliseconds) ở màn `Splash`. Nếu quá mà chưa có callback của Ad ->  `onNextAction()`.
* `timeOutHigh` (Long) *(Parallel/Sequential)*: Thời gian chờ của ID High. Nếu quá thời gian  -> kiểm tra/load Normal.

* **Single (1 Unit):**
  * Load và show 1 ID. Nếu cache có sẵn -> chờ đủ `timeMinDelay` rồi show. Nếu chưa có -> load và chờ tối đa `timeOutTotal`.
```java
ZAd.getInstance().loadAndShowSingleInterOnSplash(context, id, placement, timeOutTotal, timeMinDelay, zAdCallback);
```

* **Parallel (2 Units Song song):**
  * Load đồng thời 2 ID (`High1` và `Normal`). Ưu tiên show `High1`. Nếu `High1` chưa phản hồi sau `timeOutHigh`, check `Normal` để show. Tổng thời gian không vượt quá `timeOutTotal`.
```java
ZAd.getInstance().loadAndShowParallelInterOnSplash(context, placement, idHigh1, idNormal, timeOutTotal, timeOutHigh, timeMinDelay, zAdCallback);
```

* **Sequential (2 Units Tuần tự):**
  * Load ID `High` trước. Nếu `High` lỗi hoặc quá thời gian `timeOutHigh` -> bắt đầu load `Normal`. Ưu tiên show `High`. Tổng thời gian  không vượt quá `timeOutTotal`.
```java
ZAd.getInstance().loadAndShowSequentialInterOnSplash(context, placement, idHigh, idNormal, timeOutTotal, timeOutHigh, timeMinDelay, zAdCallback);
```

---

## PHẦN 3: REWARDED ADS

Tương tự như Interstitial, Rewarded Ads cũng 3 case : Single, Parallel, và Sequential.

* **Single:**
    * **Load:** `loadSingleRewardAdToCache(context, idAd, placement, zAdCallback)`
    * **Cache:** `isSingleRewardAdLoaded(placement)` (`true` nếu Ad ready).
    * **Show:** `showSingleRewardAdFromCache(activity, placement, rewardCallback, isReloadAds)`
* **Parallel:**
    * **Load:** `loadParallelRewardAdsToCache(...)`
    * **Cache:** `isPriorityRewardAdLoaded(placement)` (`true` nếu có ít nhất 1 Ad ready).
    * **Show:** `showParallelRewardAdsFromCache(activity, placement, zAdCallback, isReloadAds)`
* **Sequential:**
    * **Load:** `loadSequentialRewardAdsToCache(...)`
    * **Cache:** `isPriorityRewardAdLoaded(placement)` (`true` nếu có ít nhất 1 Ad ready).
    * **Show:** `showSequentialRewardAdsFromCache(activity, placement, zAdCallback, isReloadAds)`

**💡 Cách xử lý Nhận thưởng & Lỗi:**

```kotlin
override fun onUserEarnedReward(rewardItem: RewardItem?) {
    // Cộng điểm, mở khóa item cho user tại đây
}

override fun onRewardedAdClosed() {
    // Luồng tiếp theo của App
}

override fun onRewardedAdFailedToShow(codeError: Int) {
    // Luồng tiếp theo của App (lỗi show Ads)
}
```

---

## PHẦN 4: NATIVE ADS

### Parameters Detail:

Trong các hàm `loadAndShow...` hoặc `show...FromCache`, Sẽ có các tham số lưu ý sau:

* `isReloadAds` (Boolean): Sử dụng khi gọi show Ad từ cache. Nếu `true`, sau khi show Ad từ cache, SDK sẽ tự động gọi lệnh load một Ad mới vào cache cho `placement` đó.
* `isAutoReload` (Boolean): Dùng cho trường hợp auto-refresh ngầm (ví dụ: Handler lặp lại sau 30s).
  Nếu `true`, SDK sẽ **bỏ qua việc show Shimmer Loading** Chỉ khi có content mới -> update content cũ, destroy , clear ad cũ.
* `keepCacheIfUiDead` (Boolean): Nếu user ấn Back thoát màn hình trong lúc Ads đang loading (màn hình bị Destroyed):
    * Nếu `true`: SDK vẫn lưu Ad đó vào cache 
    * Nếu `false`: SDK clear cache và destroy ad.
* `onlyShowCache` (Boolean): Nếu `true`, SDK chỉ show từ Cache, `false` cache miss load and show thêm 1 lần.
* `forceExpandedOnReload` (Boolean) (Ads Collapsible): Khi Ad tự động reload lại, nếu
  `true`, SDK ép UI Large Layout, bất kể trước đó người dùng đã bấm nút thu
  nhỏ (Small Layout) hay đã xóa layout collapse.
* `timeout` (Long) (*Chỉ dành cho các hàm Load & Show Parallel*): Thời gian chờ (tính bằng milliseconds) ưu tiên hiển thị các Ad High. Trong khoảng thời gian này, sẽ đợi Ad High load xong để show. Nếu hết `timeout` mà Ad High vẫn đang loading -> chuyển sang show Ad Normal (nếu Normal ready).

---

### 4.1. Single Native

* **Load to Cache:**
```java
loadSingleNativeAdToCache(context, id, layoutCustomNative, zAdCallback, placement);
```

* **Show from Cache:**
```java
showSingleNativeAdFromCache(activity, lifecycleOwner, placement, adPlaceHolder, callback, isReloadAds);
```
* **Load and Show :**
```java
loadAndShowSingleNativeAd(activity, lifecycleOwner, id, layoutCustomNative, placement, adPlaceHolder, layoutShimmerId, isAutoReload, onlyShowCache, keepCacheIfUiDead, callback);
```
* **Cache:** `isSingleNativeAdLoaded(placement)` (`true` Ad ready).

### 4.2. Priority Native (Parallel & Sequential)

* **Load to Cache (Parallel - 4 Units):**
```java
loadParallelNativeAdsToCache(context, placement, idHigh1, idHigh2, idHigh3, idNormal, zAdCallback);
```

* **Load to Cache (Sequential - 2 Units):**
```java
loadSequentialNativeAdsToCache(context, placement, idHigh, idNormal, timeOut, zAdCallback);
```

* **Show from Cache (Parallel & Sequential):**
```java
showNativeAdPriorityFromCache(activity, lifecycleOwner, placement, layoutCustomNative, adPlaceHolder, zAdCallback, isReloadAds);
```

* **Load and Show (Parallel):**
```java
loadAndShowParallelNativeAds(activity, lifecycleOwner, placement, idHigh1, idHigh2, idHigh3, idNormal, layoutCustomNative, adPlaceHolder, layoutShimmerId, timeout, isAutoReload, keepCacheIfUiDead, callback);
```
* **Cache:** `isPriorityNativeAdLoaded(placement)` (`true` nếu có ít nhất 1 Ad ready).


### 4.3. Collapsible Native 

Sử dụng khi Native Ads có 2 trạng thái: Large (kích thước lớn) và Small (thu gọn sau khi user bấm nút Collapse). Cần truyền vào 2 layout tương ứng.

* **Single Unit (1 ID):**
  * **Load and Show:**
  ```java
  loadAndShowCollapsibleSingleNativeAds(activity, lifecycleOwner, id, placement, layoutCustomNativeLarge, adPlaceHolderLarge, layoutCustomNativeSmall, adPlaceHolderSmall, layoutShimmerId, isAutoReload, forceExpandedOnReload, keepCacheIfUiDead, callback);
  ```
  * **Show from Cache:**
  ```java
  showCollapsibleSingleNativeAdsFromCache(activity, lifecycleOwner, placement, layoutCustomNativeLarge, adPlaceHolderLarge, layoutCustomNativeSmall, adPlaceHolderSmall, forceExpandedOnReload, isReloadAds, callback);
  ```

* **Parallel (4 Units Song song):**
  * **Load and Show:**
  ```java
  loadAndShowCollapsibleParallelNativeAds(activity, lifecycleOwner, placement, idHigh1, idHigh2, idHigh3, idNormal, layoutCustomNativeLarge, adPlaceHolderLarge, layoutCustomNativeSmall, adPlaceHolderSmall, layoutShimmerId, timeout, isAutoReload, forceExpandedOnReload, keepCacheIfUiDead, callback);
  ```
  * **Show from Cache:**
  ```java
  showCollapsibleParallelNativeAdsFromCache(activity, lifecycleOwner, placement, layoutCustomNativeLarge, adPlaceHolderLarge, layoutCustomNativeSmall, adPlaceHolderSmall, forceExpandedOnReload, isReloadAds, callback);
  ```

**💡 Lưu ý quan trọng khi thiết kế Layout (UI) cho Collapsible Native:**
* Trong `layoutCustomNativeLarge`, **bắt buộc** phải có một View (ví dụ: `ImageView`) mang ID là `@id/btn_collapse_ad_large` để xử lý sự kiện chuyển từ trạng thái Large sang Small.
* Trong `layoutCustomNativeSmall`, **bắt buộc** phải có một View ImageView ID là `@id/btn_collapse_ad_small` để xử lý sự kiện đóng (loại bỏ hoàn toàn) layout Small.
* **Trường hợp đặc biệt:** Nếu  truyền tham số `layoutCustomNativeSmall = null` (và `adPlaceHolderSmall = null`), khi user click vào `btn_collapse_ad_large`, SDK sẽ loại bỏ (dismiss) hoàn toàn layout Large mà không chuyển sang trạng thái Small, dùng cho trường hợp tắt luôn collapse.

---

## PHẦN 5: MEMORY MANAGEMENT

Destroy Ads  trong các hàm `onDestroy()` hoặc `onStop()` , hoặc ở màn hình khác (tùy vào case thực tế trên App)của
Activity/Fragment để tránh Memory Leak .

### 5.1. Các hàm Destroy Native Ads

* **`destroyAdNativeShowing(placement)`**:
    * *Chức năng:* Destroy và xóa Ad **đã được show** trên màn hình (xóa luôn cache của Ad đó).
    * *Usecase:* Khi di chuyển sang các màn hình khác, chỉ clear ad đã show.
* **`destroyAdNative(placement)`**:
    * *Chức năng:* Xóa và destroy **toàn bộ** Ad của `placement` này, kể cả các Ad đang nằm chờ
      trong Cache (chưa được show).
    * *Usecase:* Gọi trong `onDestroy()` khi chuyển sang màn hình khác với nhu cầu không sử dụng ads ở placement đó nữa (ví dụ language, Onboarding).

---


### 5.2. Destroy All

* **`destroyAllAds()`**:
    * *Chức năng:* Dọn dẹp sạch sẽ toàn bộ Cache của Interstitial, Native, và Rewarded.
    * *Usecase:* khi người dùng vừa thanh toán thành công IAP Premium (Remove Ads) hoặc khi
      người dùng Logout/Thoát hẳn App ..., giải phóng hoàn toàn bộ nhớ.

---
**💡 Tips :**

1. Luôn check `activity.canLoadAd()` (xem remote config có cho phép show không, mạng có kết nối
   không, user đã mua IAP chưa) trước khi gọi các hàm trong `ZAd`.
2. Tránh gọi trực tiếp `ZAd.getInstance()` ở Fragment/Activity nên Tạo file `AdsManager.kt` Trên module App
   để quản lý tập trung.