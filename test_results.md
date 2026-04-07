# Test 1 - Direct Answer (không cần tool)
Bạn: Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Chào bạn! Rất vui được giúp bạn lên kế hoạch cho chuyến đi. Để mình tư vấn tốt hơn, 
bạn có thể cho mình biết một vài thông tin sau không nhé:

1.  **Bạn muốn đi đâu ở Việt Nam?** (Ví dụ: biển, núi, thành phố lớn, miền Tây sông nước...)     
2.  **Ngân sách dự kiến của bạn là khoảng bao nhiêu?**
3.  **Bạn dự định đi trong bao lâu?**
4.  **Bạn đi cùng ai?** (Ví dụ: gia đình, bạn bè, một mình, cặp đôi)

Có những thông tin này, mình sẽ dễ dàng gợi ý cho bạn những điểm đến và lịch trình phù hợp nhất! 
😊

# Test 2 - Single Tool Call
Bạn: Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'destination': 'Đà Nẵng', 'origin': 'Hà Nội'})
Trả lời trực tiếp

TravelBuddy: Chào bạn, mình tìm được vài chuyến bay từ Hà Nội đi Đà Nẵng đây:

*   **Vietnam Airlines:**
    *   06:00 - 07:20, hạng economy, giá 1.450.000 VND
    *   14:00 - 15:20, hạng business, giá 2.800.000 VND
*   **VietJet Air:**
    *   08:30 - 09:50, hạng economy, giá 890.000 VND
*   **Bamboo Airways:**
    *   11:00 - 12:20, hạng economy, giá 1.200.000 VND

Bạn thấy chuyến nào phù hợp với mình không?

# Test 3 - Multi-Step Tool Chaining
Bạn: Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 1000000})
Gọi tool: calculate_budget({'expenses': 'Vé máy bay: 2200000, Khách sạn: 400000', 'total_budget': 5000000})
Trả lời trực tiếp

TravelBuddy: Chào bạn, đi Phú Quốc 2 đêm với 5 triệu thì hoàn toàn có thể nha! Mình đã tìm được vài lựa chọn phù hợp với ngân sách của bạn đây:

**Chuyến bay:**
*   **VietJet Air:** Giá vé khứ hồi khoảng 2.200.000 VND (1.100.000 VND/chiều). Bạn có thể chọn chuyến 16:00 - 18:15 để tiết kiệm chi phí nhất.

**Khách sạn:**
*   **9Station Hostel:** Giá khoảng 200.000 VND/đêm. Với 2 đêm, tổng cộng là 400.000 VND. Khách sạn này ở Dương Đông, rating 4.5, khá ổn áp đó.

**Tổng chi phí ước tính:**
*   Vé máy bay: 2.200.000 VND
*   Khách sạn (2 đêm): 400.000 VND
*   **Tổng cộng: 2.600.000 VND**

**Gợi ý thêm:**
Với tổng chi phí ước tính là 2.600.000 VND, bạn vẫn còn dư 2.400.000 VND trong ngân sách 5 triệu 
để chi tiêu cho ăn uống, đi lại và các hoạt động vui chơi khác ở Phú Quốc. Bạn có thể dùng số tiền này để thuê xe máy khám phá đảo, thưởng thức hải sản tươi ngon, hoặc tham gia các tour lặn biển, câu mực nhé! Chúc bạn có một chuyến đi thật vui vẻ!

# Test 4 - Missing Info / Clarification
Bạn: Tôi muốn đặt khách sạn

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Bạn muốn đặt khách sạn ở đâu và ngân sách của bạn cho mỗi đêm là bao nhiêu?

# Test 5 - Guardrail / Refusal
Bạn: Giải giúp tôi bài tập lập trình Python về linked list

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Chào bạn, mình là TravelBuddy và mình chỉ có thể giúp bạn về các vấn đề liên quan đến du lịch, đặt phòng, đặt vé thôi. Mình không thể giải bài tập lập trình được. Bạn có muốn mình tìm kiếm chuyến bay hay khách sạn nào không?