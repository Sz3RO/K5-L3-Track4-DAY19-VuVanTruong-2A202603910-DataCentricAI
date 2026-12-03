# Bonus · K5-L3-Track4-DAY19-VuVanTruong-2A202603910

## ⭐ Mô hình C — đêm giả (5 điểm)

C = D19-v1 + 60 ảnh `lam_toi` sinh từ 60 khung train sáng, train cùng cấu hình A/B (CUDA T4, 15 epoch, imgsz 640), đánh giá trên cùng test niêm phong.

| Mô hình | mAP50 toàn tập | mAP50 tối | recall người tối |
|---|---:|---:|---:|
| A · D19-v1 | 0.291 | 0.281 | 0.288 |
| B · D19-v2 | 0.299 | 0.298 | 0.270 |
| C · v1 + đêm giả | 0.294 | 0.276 | 0.285 |

Giải thích: đêm giả (gamma + ám xanh + nhiễu Gauss) làm tối đồng đều, thiếu đèn đường/đèn pha, bóng đổ và vùng chói cục bộ như hai ảnh test T0012 (V=47.5) và T0018 (V=37.2). C gần A ở recall người tối (0.285 so với 0.288) và thấp hơn một chút ở mAP50 tối (0.276 so với 0.281), nên đêm giả chưa cho thấy lợi ích so với không thêm gì. So với B, hai chỉ số trái chiều: C thấp hơn ở mAP50 tối (0.276 so với 0.298) nhưng cao hơn ở recall người tối (0.285 so với 0.270).

Kết luận: **chưa đủ bằng chứng** để nói đêm giả thay được hay không thay được đêm thật, vì mỗi mô hình chỉ train một seed và lát tối chỉ có 42 khung từ 10 phiên. Sự thiếu đèn đường và vùng chói là lý do hợp lý để đêm giả kém đêm thật ở mAP50 tối, nhưng phép đo này chưa tách riêng được nguyên nhân đó. Muốn kết luận cần train nhiều seed và tính khoảng tin cậy của hiệu C − B theo phiên.

## ⭐ Bài tập về nhà 2 — hàng chờ không dùng hộp dự đoán (5 điểm)

Thay `bat_dinh` (từ hộp M0) bằng tín hiệu độ sáng `1 − V/255` (ảnh tối hơn → ưu tiên hơn), chạy cùng chính sách K với **cùng ngân sách 60 suất**, trần 4 khung/phiên, 30% ngẫu nhiên, seed 0.

| Chính sách | Khung | Phiên | Phiên tối | Khung thuộc phiên tối | M0 không đề xuất người |
|---|---:|---:|---:|---:|---:|
| K (bat_dinh từ hộp M0) | 60 | 19 | 8 | 22 | 5 |
| K' (độ sáng thay bat_dinh) | 60 | 18 | 9 | 34 | 17 |

Nhận xét: tín hiệu độ sáng phủ thêm 1 phiên tối (9 so với 8) và 34 khung thuộc phiên tối so với 22 của K, nhưng kéo theo 17 khung M0 không đề xuất người thay vì 5 — đánh đổi giữa độ phủ đêm và độ tin cậy của hàng chờ. Ngân sách 60 đã cạn ở Phần 5 nên phép so sánh này chỉ phân tích chính sách, không gửi thêm khung và không làm đổi D19-v2 hay kết quả A/B.
