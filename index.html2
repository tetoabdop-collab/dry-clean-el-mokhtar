document.addEventListener("DOMContentLoaded", () => {
  // 1) تحديث السنة تلقائيًا في الفوتر
  const yearEl = document.getElementById("year");
  if (yearEl) {
    yearEl.textContent = new Date().getFullYear();
  }

  // 2) إعدادات التواصل الموحدة (بدّل الرقم الدولي الفعلي هنا مرة واحدة)
  const phoneInternational = "20XXXXXXXXXX";
  const defaultMessage = encodeURIComponent(
    "أهلاً عم مختار، عندي استفسار بخصوص خدمات داري كلين المختار."
  );

  // ربط أزرار الاتصال المباشر
  document.querySelectorAll("[data-call-link]").forEach((el) => {
    if (phoneInternational !== "20XXXXXXXXXX") {
      el.setAttribute("href", `tel:+${phoneInternation
  });

  // ربط أزرار واتساب السريعة
  document.querySelectorAll("[data-wa-link]").forEach((el) => {
    if (phoneInternational !== "20XXXXXXXXXX") {
      el.setAttribute(
        "href",
        `https://wa.me/${phoneInternational}?text=${defaultMessage}`
      );
    }
  });

  // 3) ربط روابط قناة يوتيوب الرسمية (@abdop123)
  const youtubeChannelUrl = "https://www.youtube.com/@abdop123";
  const youtubeShortsUrl = "https://www.youtube.com/@abdop123/shorts";

  document.querySelectorAll("[data-yt-channel]").forEach((el) => {
    el.setAttribute("href", youtubeChannelUrl);
  });

  document.querySelectorAll("[data-yt-shorts]").forEach((el) => {
    el.setAttribute("href", youtubeShortsUrl);
  });

  // 4) نسخ العنوان بضغطة واحدة (مع بديل متوافق مع الموبايل)
  const copyBtn = document.getElementById("copy-address-btn");
  const copyStatus = document.getElementById("copy-address-status");
  const addressText = "35 سكة الحبانبة، الدرب الأحمر، محافظة القاهرة";

  if (copyBtn) {
    copyBtn.addEventListener("click", async () => {
      try {
        if (navigator.clipboard && window.isSecureContext) {
          await navigator.clipboard.writeText(addressText);
        } else {
          const tempInput = document.createElement("textarea");
          tempInput.value = addressText;
          tempInput.setAttribute("readonly", "");
          tempInput.style.position = "absolute";
          tempInput.style.left = "-9999px";
          document.body.appendChild(tempInput);
          tempInput.select();
          document.execCommand("copy");
          document.body.removeChild(tempInput);
        }
        if (copyStatus) copyStatus.textContent = "تم نسخ العنوان بنجاح.";
      } catch {
        if (copyStatus) copyStatus.textContent = addressText;
      }
    });
  }

  // 5) نموذج الحجز السريع (الاسم + المنطقة + الخدمة -> واتساب)
  const bookingForm = document.getElementById("dary-booking-form");
  if (bookingForm) {
    bookingForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const name = document.getElementById("client-name")?.value.trim() || "";
      const area = document.getElementById("client-area")?.value.trim() || "";
      const service = document.getElementById("client-service")?.value || "";

      const text = encodeURIComponent(
        `أهلاً عم مختار، أرغب في حجز خدمة مع داري كلين المختار:\n- الاسم: ${name}\n- المنطقة: ${area}\n- الخدمة: ${service}`
      );

      const targetNumber =
        phoneInternational !== "20XXXXXXXXXX" ? phoneInternational : "";
      const url = targetNumber
        ? `https://wa.me/${targetNumber}?text=${text}`
        : `https://wa.me/?text=${text}`;

      window.open(url, "_blank", "noopener,noreferrer");
    });
  }
});
