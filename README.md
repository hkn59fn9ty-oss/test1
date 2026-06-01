<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Đánh Giá Phát Âm Anh - Mỹ</title>
    <style>
        :root {
            --primary-color: #2563eb;
            --success-color: #16a34a;
            --warning-color: #ea580c;
            --danger-color: #dc2626;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-color: #1e293b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .container {
            width: 100%;
            max-width: 800px;
            background: var(--card-bg);
            padding: 30px;
            border-radius: 16px;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }

        h1 {
            text-align: center;
            color: var(--primary-color);
            margin-bottom: 25px;
        }

        .navigator {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            background: #f1f5f9;
            padding: 10px 15px;
            border-radius: 8px;
        }

        select {
            padding: 8px 12px;
            border-radius: 6px;
            border: 1px solid #cbd5e1;
            font-size: 14px;
            outline: none;
            cursor: pointer;
        }

        .question-box {
            background: #f8fafc;
            border-left: 5px solid var(--primary-color);
            padding: 20px;
            border-radius: 0 12px 12px 0;
            margin-bottom: 25px;
        }

        .q-eng {
            font-size: 22px;
            font-weight: 600;
            color: #0f172a;
            margin: 0 0 8px 0;
        }

        .q-vie {
            font-size: 16px;
            color: #64748b;
            margin: 0;
            style: italic;
        }

        .controls {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-bottom: 25px;
        }

        button {
            padding: 12px 24px;
            font-size: 16px;
            font-weight: 500;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .btn-speak { background-color: var(--primary-color); color: white; }
        .btn-speak:hover { background-color: #1d4ed8; }
        .btn-speak.recording { background-color: var(--danger-color); animation: pulse 1.5s infinite; }
        
        .btn-nav { background-color: #e2e8f0; color: #334155; }
        .btn-nav:hover { background-color: #cbd5e1; }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.6; }
            100% { opacity: 1; }
        }

        .result-section {
            border-top: 1px solid #e2e8f0;
            padding-top: 20px;
            display: none;
        }

        .score-badge {
            font-size: 24px;
            font-weight: 700;
            text-align: center;
            margin-bottom: 15px;
            padding: 10px;
            border-radius: 8px;
        }

        .score-high { color: var(--success-color); background: #f0fdf4; }
        .score-med { color: var(--warning-color); background: #fff7ed; }
        .score-low { color: var(--danger-color); background: #fef2f2; }

        .transcript-box {
            background: #f1f5f9;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            font-size: 16px;
        }

        .audio-correct-box {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #eff6ff;
            border: 1px solid #bfdbfe;
            padding: 12px 20px;
            border-radius: 8px;
            margin-top: 15px;
        }

        .btn-listen-native {
            background-color: #3b82f6;
            color: white;
            padding: 8px 16px;
            font-size: 14px;
        }
        .btn-listen-native:hover { background-color: #2563eb; }
    </style>
</head>
<body>

<div class="container">
    <h1>AI Pronunciation Coach (US Accent)</h1>
    
    <div class="navigator">
        <select id="categorySelect" onchange="changeCategory()">
            <option value="0">1. Chào hỏi & Thông tin cá nhân</option>
            <option value="1">2. Gia đình & Bạn bè</option>
            <option value="2">3. Thói quen hàng ngày</option>
            <option value="3">4. Sở thích & Thời gian rảnh</option>
            <option value="4">5. Đồ ăn & Thức uống</option>
            <option value="5">6. Công việc & Học tập</option>
            <option value="6">7. Du lịch & Di chuyển</option>
            <option value="7">8. Thời tiết & Thiên nhiên</option>
            <option value="8">9. Mua sắm & Quần áo</option>
            <option value="9">10. Sức khỏe & Cảm xúc</option>
        </select>
        <div>
            <span id="questionIndex">1/20</span>
        </div>
    </div>

    <div class="question-box">
        <p class="q-eng" id="questionEng">What is your name?</p>
        <p class="q-vie" id="questionVie">Bạn tên là gì?</p>
    </div>

    <div class="controls">
        <button class="btn-nav" onclick="prevQuestion()">◀ Trước</button>
        <button class="btn-speak" id="btnRecord" onclick="toggleRecording()">
            <span id="micIcon">🎤</span> <span id="btnText">Ấn để Trả lời</span>
        </button>
        <button class="btn-nav" onclick="nextQuestion()">Sau ▶</button>
    </div>

    <div class="result-section" id="resultSection">
        <div id="scoreBadge" class="score-badge">Điểm số: 100%</div>
        <div class="transcript-box">
            <strong>Hệ thống nghe được:</strong> 
            <p id="transcriptText" style="margin: 5px 0 0 0; color: #334155; font-style: italic;"></p>
        </div>
        
        <div class="audio-correct-box" id="audioCorrection" style="display: none;">
            <div>
                <strong style="color: #1e40af;">💡 Gợi ý luyện tập:</strong>
                <p style="margin: 5px 0 0 0; font-size: 14px; color: #1e3a8a;">Nghe cách phát âm chuẩn câu hỏi này để cải thiện ngữ điệu:</p>
            </div>
            <button class="btn-listen-native" onclick="playNativeAudio()">🔊 Nghe mẫu</button>
        </div>
    </div>
</div>

<script>
    // Dữ liệu 10 chủ đề hoàn chỉnh theo yêu cầu của bạn
    const data = [
        {
            category: "Chào hỏi & Thông tin cá nhân",
            questions: [
                { eng: "What is your name?", vie: "Bạn tên là gì?" },
                { eng: "How are you today?", vie: "Hôm nay bạn thế nào?" },
                { eng: "Where are you from?", vie: "Bạn đến từ đâu?" },
                { eng: "Where do you live?", vie: "Bạn sống ở đâu?" },
                { eng: "How old are you?", vie: "Bạn bao nhiêu tuổi?" },
                { eng: "When is your birthday?", vie: "Sinh nhật bạn khi nào?" },
                { eng: "What is your phone number?", vie: "Số điện thoại của bạn là gì?" },
                { eng: "What is your email address?", vie: "Địa chỉ email của bạn là gì?" },
                { eng: "Are you single or married?", vie: "Bạn độc thân hay đã kết hôn?" },
                { eng: "Do you have any pets?", vie: "Bạn có nuôi thú cưng không?" },
                { eng: "Nice to meet you, and you?", vie: "Rất vui được gặp bạn, còn bạn thì sao?" },
                { eng: "How do you spell your name?", vie: "Bạn đánh vần tên mình thế nào?" },
                { eng: "What is your surname?", vie: "Họ của bạn là gì?" },
                { eng: "Who do you live with?", vie: "Bạn sống với ai?" },
                { eng: "Do you live in a house or an apartment?", vie: "Bạn sống ở nhà đất hay chung cư?" },
                { eng: "What is your nationality?", vie: "Quốc tịch của bạn là gì?" },
                { eng: "Are you having a good day?", vie: "Hôm nay của bạn tốt chứ?" },
                { eng: "Can you speak English?", vie: "Bạn có nói được tiếng Anh không?" },
                { eng: "What languages do you speak?", vie: "Bạn nói được những ngôn ngữ nào?" },
                { eng: "Where were you born?", vie: "Bạn sinh ra ở đâu?" }
            ]
        },
        {
            category: "Gia đình & Bạn bè",
            questions: [
                { eng: "How many people are in your family?", vie: "Gia đình bạn có bao nhiêu người?" },
                { eng: "Do you have any brothers or sisters?", vie: "Bạn có anh chị em nào không?" },
                { eng: "What is your mother's name?", vie: "Mẹ bạn tên là gì?" },
                { eng: "How old is your father?", vie: "Bố bạn bao nhiêu tuổi?" },
                { eng: "What does your brother do?", vie: "Anh/em trai bạn làm nghề gì?" },
                { eng: "Are you close to your parents?", vie: "Bạn có thân với bố mẹ không?" },
                { eng: "Who is your best friend?", vie: "Bạn thân nhất của bạn là ai?" },
                { eng: "Where did you meet your best friend?", vie: "Bạn gặp bạn thân của mình ở đâu?" },
                { eng: "Do you often see your grandparents?", vie: "Bạn có thường thăm ông bà không?" },
                { eng: "Do you have a large family?", vie: "Gia đình bạn có đông người không?" },
                { eng: "What do you do with your family on weekends?", vie: "Bạn làm gì với gia đình vào cuối tuần?" },
                { eng: "Is your family friendly?", vie: "Gia đình bạn có thân thiện không?" },
                { eng: "Do you look like your mother or your father?", vie: "Bạn trông giống mẹ hay bố hơn?" },
                { eng: "Are you the oldest child?", vie: "Bạn có phải là con cả không?" },
                { eng: "How often do you meet your friends?", vie: "Bạn có thường gặp bạn bè không?" },
                { eng: "What do you usually do with your friends?", vie: "Bạn thường làm gì cùng bạn bè?" },
                { eng: "Do you have friends from other countries?", vie: "Bạn có bạn bè từ nước khác không?" },
                { eng: "Are your friends funny?", vie: "Bạn bè của bạn có vui tính không?" },
                { eng: "Who cooks in your family?", vie: "Ai là người nấu ăn trong gia đình bạn?" },
                { eng: "Do you love your family?", vie: "Bạn có yêu gia đình mình không?" }
            ]
        },
        {
            category: "Thói quen hàng ngày",
            questions: [
                { eng: "What time do you wake up?", vie: "Bạn thức dậy lúc mấy giờ?" },
                { eng: "Do you get up early?", vie: "Bạn có dậy sớm không?" },
                { eng: "What do you usually have for breakfast?", vie: "Bạn thường ăn gì vào bữa sáng?" },
                { eng: "Do you drink coffee in the morning?", vie: "Bạn có uống cà phê buổi sáng không?" },
                { eng: "What time do you go to work/school?", vie: "Bạn đi làm/đi học lúc mấy giờ?" },
                { eng: "How do you go to work/school?", vie: "Bạn đi làm/đi học bằng phương tiện gì?" },
                { eng: "What do you do in the morning?", vie: "Bạn làm gì vào buổi sáng?" },
                { eng: "Where do you have lunch?", vie: "Bạn ăn trưa ở đâu?" },
                { eng: "Who do you have lunch with?", vie: "Bạn ăn trưa với ai?" },
                { eng: "What time do you finish work/school?", vie: "Mấy giờ bạn tan làm/tan học?" },
                { eng: "What do you do in the evening?", vie: "Bạn làm gì vào buổi tối?" },
                { eng: "Do you watch TV after dinner?", vie: "Bạn có xem tivi sau bữa tối không?" },
                { eng: "When do you do your homework?", vie: "Bạn làm bài tập về nhà khi nào?" },
                { eng: "Do you exercise every day?", vie: "Bạn có tập thể dục mỗi ngày không?" },
                { eng: "What time do you have dinner?", vie: "Bạn ăn tối lúc mấy giờ?" },
                { eng: "Do you cook dinner?", vie: "Bạn có nấu bữa tối không?" },
                { eng: "What do you do before bed?", vie: "Bạn làm gì trước khi đi ngủ?" },
                { eng: "What time do you go to sleep?", vie: "Bạn đi ngủ lúc mấy giờ?" },
                { eng: "Do you sleep well?", vie: "Bạn ngủ có ngon không?" },
                { eng: "What do you do on weekends?", vie: "Bạn làm gì vào cuối tuần?" }
            ]
        },
        {
            category: "Sở thích & Thời gian rảnh",
            questions: [
                { eng: "What is your hobby?", vie: "Sở thích của bạn là gì?" },
                { eng: "What do you do in your free time?", vie: "Bạn làm gì vào thời gian rảnh?" },
                { eng: "Do you like listening to music?", vie: "Bạn có thích nghe nhạc không?" },
                { eng: "What kind of music do you like?", vie: "Bạn thích thể loại nhạc nào?" },
                { eng: "Can you play the guitar?", vie: "Bạn có biết đánh đàn guitar không?" },
                { eng: "Do you like reading books?", vie: "Bạn có thích đọc sách không?" },
                { eng: "What is your favorite book?", vie: "Cuốn sách yêu thích của bạn là gì?" },
                { eng: "Do you like watching movies?", vie: "Bạn có thích xem phim không?" },
                { eng: "What is your favorite movie?", vie: "Bộ phim yêu thích của bạn là gì?" },
                { eng: "Do you play sports?", vie: "Bạn có chơi thể thao không?" },
                { eng: "What sport do you like?", vie: "Bạn thích môn thể thao nào?" },
                { eng: "Do you play video games?", vie: "Bạn có chơi trò chơi điện tử không?" },
                { eng: "Do you like taking photos?", vie: "Bạn có thích chụp ảnh không?" },
                { eng: "How often do you go to the cinema?", vie: "Bạn có thường đi xem phim rạp không?" },
                { eng: "Do you like gardening?", vie: "Bạn có thích làm vườn không?" },
                { eng: "Can you sing?", vie: "Bạn có biết hát không?" },
                { eng: "Do you like dancing?", vie: "Bạn có thích nhảy múa không?" },
                { eng: "Who do you hang out with?", vie: "Bạn thường đi chơi với ai?" },
                { eng: "Do you collect anything?", vie: "Bạn có sưu tầm thứ gì không?" },
                { eng: "Do you like painting?", vie: "Bạn có thích vẽ tranh không?" }
            ]
        },
        {
            category: "Đồ ăn & Thức uống",
            questions: [
                { eng: "What is your favorite food?", vie: "Món ăn yêu thích của bạn là gì?" },
                { eng: "Do you like fast food?", vie: "Bạn có thích thức ăn nhanh không?" },
                { eng: "What do you like to drink?", vie: "Bạn thích uống gì?" },
                { eng: "Can you cook?", vie: "Bạn có biết nấu ăn không?" },
                { eng: "How often do you eat out?", vie: "Bạn có thường đi ăn ngoài không?" },
                { eng: "What is your favorite restaurant?", vie: "Nhà hàng yêu thích của bạn là gì?" },
                { eng: "Do you eat vegetables?", vie: "Bạn có ăn rau không?" },
                { eng: "Do you like spicy food?", vie: "Bạn có thích đồ ăn cay không?" },
                { eng: "What do you eat for breakfast?", vie: "Bạn ăn gì vào bữa sáng?" },
                { eng: "Do you like sweet or salty food?", vie: "Bạn thích đồ ăn ngọt hay mặn?" },
                { eng: "Do you drink tea or coffee?", vie: "Bạn uống trà hay cà phê?" },
                { eng: "What is your favorite fruit?", vie: "Loại trái cây bạn thích là gì?" },
                { eng: "Do you like ice cream?", vie: "Bạn có thích ăn kem không?" },
                { eng: "Have you ever tried sushi?", vie: "Bạn đã từng thử món sushi chưa?" },
                { eng: "Who is the best cook in your family?", vie: "Ai nấu ăn ngon nhất trong nhà bạn?" },
                { eng: "Do you eat healthy food?", vie: "Bạn có ăn uống lành mạnh không?" },
                { eng: "How much water do you drink a day?", vie: "Bạn uống bao nhiêu nước mỗi ngày?" },
                { eng: "Do you like chocolate?", vie: "Bạn có thích sô-cô-la không?" },
                { eng: "What is your favorite dessert?", vie: "Món tráng miệng bạn thích là gì?" },
                { eng: "Do you eat meat?", vie: "Bạn có ăn thịt không?" }
            ]
        },
        {
            category: "Công việc & Học tập",
            questions: [
                { eng: "What is your job?", vie: "Công việc của bạn là gì?" },
                { eng: "Are you a student?", vie: "Bạn có phải là học sinh/sinh viên không?" },
                { eng: "Where do you work?", vie: "Bạn làm việc ở đâu?" },
                { eng: "Do you like your job?", vie: "Bạn có thích công việc của mình không?" },
                { eng: "What is your favorite subject?", vie: "Môn học yêu thích của bạn là gì?" },
                { eng: "Do you like studying English?", vie: "Bạn có thích học tiếng Anh không?" },
                { eng: "Is your job hard?", vie: "Công việc của bạn có vất vả không?" },
                { eng: "How many hours do you work every day?", vie: "Mỗi ngày bạn làm việc mấy tiếng?" },
                { eng: "Do you work on weekends?", vie: "Bạn có làm việc vào cuối tuần không?" },
                { eng: "Who is your favorite teacher?", vie: "Giáo viên yêu thích của bạn là ai?" },
                { eng: "What time does your class start?", vie: "Lớp học của bạn bắt đầu lúc mấy giờ?" },
                { eng: "Do you have a lot of homework?", vie: "Bạn có nhiều bài tập về nhà không?" },
                { eng: "Is your school/office big?", vie: "Trường/công ty của bạn có lớn không?" },
                { eng: "Do you use a computer at work?", vie: "Bạn có dùng máy tính khi làm việc không?" },
                { eng: "What do you want to be in the future?", vie: "Tương lai bạn muốn làm nghề gì?" },
                { eng: "Are your colleagues friendly?", vie: "Đồng nghiệp của bạn có thân thiện không?" },
                { eng: "Do you study at night?", vie: "Bạn có học bài vào ban đêm không?" },
                { eng: "How do you go to school/office?", vie: "Bạn đi đến trường/công ty bằng gì?" },
                { eng: "Do you have meetings today?", vie: "Hôm nay bạn có cuộc họp nào không?" },
                { eng: "Are you busy today?", vie: "Hôm nay bạn có bận không?" }
            ]
        },
        {
            category: "Du lịch & Di chuyển",
            questions: [
                { eng: "Do you like traveling?", vie: "Bạn có thích đi du lịch không?" },
                { eng: "Where did you go last summer?", vie: "Mùa hè năm ngoái bạn đã đi đâu?" },
                { eng: "Do you prefer the beach or the mountains?", vie: "Bạn thích đi biển hay đi núi hơn?" },
                { eng: "Have you ever traveled abroad?", vie: "Bạn đã bao giờ đi nước ngoài chưa?" },
                { eng: "How often do you take a bus?", vie: "Bạn có thường đi xe buýt không?" },
                { eng: "Can you drive a car?", vie: "Bạn có biết lái xe hơi không?" },
                { eng: "Do you have a motorbike?", vie: "Bạn có xe máy không?" },
                { eng: "How do you usually travel?", vie: "Bạn thường di chuyển bằng phương tiện gì?" },
                { eng: "Do you like flying?", vie: "Bạn có thích đi máy bay không?" },
                { eng: "What is your favorite city?", vie: "Thành phố yêu thích của bạn là gì?" },
                { eng: "Who do you usually travel with?", vie: "Bạn thường đi du lịch với ai?" },
                { eng: "Do you stay in hotels?", vie: "Bạn có ở khách sạn không?" },
                { eng: "Have you ever been to a museum?", vie: "Bạn đã từng đến bảo tàng chưa?" },
                { eng: "Do you like taking a train?", vie: "Bạn có thích đi tàu hỏa không?" },
                { eng: "Is traffic bad in your city?", vie: "Giao thông ở thành phố bạn có tệ không?" },
                { eng: "How long does it take to get to work?", vie: "Bạn mất bao lâu để đi đến chỗ làm?" },
                { eng: "Do you take taxis?", vie: "Bạn có hay đi taxi không?" },
                { eng: "What country do you want to visit?", vie: "Bạn muốn đến thăm quốc gia nào?" },
                { eng: "Do you prefer long or short trips?", vie: "Bạn thích những chuyến đi dài hay ngắn?" },
                { eng: "Do you take photos when traveling?", vie: "Bạn có chụp ảnh khi đi du lịch không?" }
            ]
        },
        {
            category: "Thời tiết & Thiên nhiên",
            questions: [
                { eng: "What is the weather like today?", vie: "Thời tiết hôm nay thế nào?" },
                { eng: "Do you like rain?", vie: "Bạn có thích trời mưa không?" },
                { eng: "What is your favorite season?", vie: "Mùa yêu thích của bạn là gì?" },
                { eng: "Is it hot today?", vie: "Hôm nay trời có nóng không?" },
                { eng: "Do you like snow?", vie: "Bạn có thích tuyết không?" },
                { eng: "Does it snow in your country?", vie: "Nước bạn có tuyết rơi không?" },
                { eng: "Do you prefer summer or winter?", vie: "Bạn thích mùa hè hay mùa đông hơn?" },
                { eng: "Do you like sunny days?", vie: "Bạn có thích những ngày nắng không?" },
                { eng: "Are you afraid of storms?", vie: "Bạn có sợ bão không?" },
                { eng: "Do you like going to the park?", vie: "Bạn có thích ra công viên không?" },
                { eng: "Do you have any plants in your house?", vie: "Trong nhà bạn có trồng cây không?" },
                { eng: "What is your favorite animal?", vie: "Con vật bạn yêu thích là gì?" },
                { eng: "Do you like the ocean?", vie: "Bạn có thích đại dương không?" },
                { eng: "Do you like the forest?", vie: "Bạn có thích rừng không?" },
                { eng: "Is it cold in your city?", vie: "Thành phố của bạn có lạnh không?" },
                { eng: "Do you watch the weather forecast?", vie: "Bạn có xem dự báo thời tiết không?" },
                { eng: "What do you do on a rainy day?", vie: "Bạn làm gì vào một ngày mưa?" },
                { eng: "What do you wear on a sunny day?", vie: "Bạn mặc gì vào một ngày nắng?" },
                { eng: "Are there many trees in your city?", vie: "Thành phố của bạn có nhiều cây không?" },
                { eng: "Do you like listening to the birds?", vie: "Bạn có thích nghe chim hót không?" }
            ]
        },
        {
            category: "Mua sắm & Quần áo",
            questions: [
                { eng: "Do you like shopping?", vie: "Bạn có thích đi mua sắm không?" },
                { eng: "How often do you go shopping?", vie: "Bạn có thường đi mua sắm không?" },
                { eng: "Where do you buy your clothes?", vie: "Bạn mua quần áo ở đâu?" },
                { eng: "What is your favorite color?", vie: "Màu sắc yêu thích của bạn là gì?" },
                { eng: "Do you like wearing jeans?", vie: "Bạn có thích mặc quần jeans không?" },
                { eng: "What are you wearing today?", vie: "Hôm nay bạn đang mặc gì?" },
                { eng: "Do you wear uniforms?", vie: "Bạn có mặc đồng phục không?" },
                { eng: "Do you like wearing a dress?", vie: "Bạn có thích mặc váy không?" },
                { eng: "Are clothes expensive in your city?", vie: "Quần áo ở thành phố bạn có đắt không?" },
                { eng: "Do you prefer online shopping?", vie: "Bạn có thích mua sắm trực tuyến hơn không?" },
                { eng: "Do you like buying shoes?", vie: "Bạn có thích mua giày không?" },
                { eng: "What do you wear to work?", vie: "Bạn mặc gì khi đi làm?" },
                { eng: "Do you go to the supermarket?", vie: "Bạn có đi siêu thị không?" },
                { eng: "Who do you go shopping with?", vie: "Bạn đi mua sắm cùng ai?" },
                { eng: "Do you like wearing hats?", vie: "Bạn có thích đội mũ không?" },
                { eng: "What size are you?", vie: "Bạn mặc size bao nhiêu?" },
                { eng: "How much is this?", vie: "Cái này giá bao nhiêu?" },
                { eng: "Do you pay by cash or card?", vie: "Bạn thanh toán bằng tiền mặt hay thẻ?" },
                { eng: "Do you buy gifts for your friends?", vie: "Bạn có hay mua quà cho bạn bè không?" },
                { eng: "Do you like fashion?", vie: "Bạn có thích thời trang không?" }
            ]
        },
        {
            category: "Sức khỏe & Cảm xúc",
            questions: [
                { eng: "How do you feel today?", vie: "Hôm nay bạn cảm thấy thế nào?" },
                { eng: "Are you tired?", vie: "Bạn có mệt không?" },
                { eng: "Are you happy right now?", vie: "Bây giờ bạn có đang vui không?" },
                { eng: "What makes you smile?", vie: "Điều gì làm bạn mỉm cười?" },
                { eng: "Are you hungry?", vie: "Bạn có đói không?" },
                { eng: "Are you thirsty?", vie: "Bạn có khát không?" },
                { eng: "Do you feel sick?", vie: "Bạn có thấy ốm không?" },
                { eng: "Do you do exercise?", vie: "Bạn có tập thể dục không?" },
                { eng: "How many hours do you sleep?", vie: "Bạn ngủ bao nhiêu tiếng mỗi đêm?" },
                { eng: "Do you drink alcohol?", vie: "Bạn có uống rượu bia không?" },
                { eng: "Do you smoke?", vie: "Bạn có hút thuốc không?" },
                { eng: "Do you feel stressed?", vie: "Bạn có cảm thấy căng thẳng không?" },
                { eng: "Are you afraid of spiders?", vie: "Bạn có sợ nhện không?" },
                { eng: "What do you do when you are sad?", vie: "Bạn làm gì khi buồn?" },
                { eng: "Do you take vitamins?", vie: "Bạn có uống vitamin không?" },
                { eng: "Have you got a cold?", vie: "Bạn có đang bị cảm lạnh không?" },
                { eng: "Does your head hurt?", vie: "Bạn có bị đau đầu không?" },
                { eng: "Are you excited about the weekend?", vie: "Bạn có háo hức mong đến cuối tuần không?" },
                { eng: "Do you feel relaxed at home?", vie: "Bạn có thấy thư giãn khi ở nhà không?" },
                { eng: "Do you take care of your health?", vie: "Bạn có quan tâm đến sức khỏe của mình không?" }
            ]
        }
    ];

    let currentCat = 0;
    let currentQ = 0;
    let isRecording = false;
    let recognition;

    // Khởi tạo tính năng nhận diện giọng nói
    if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        recognition = new SpeechRecognition();
        recognition.continuous = false;
        recognition.lang = 'en-US'; // Chuẩn tiếng Anh - Mỹ
        recognition.interimResults = false;

        recognition.onstart = () => {
            isRecording = true;
            document.getElementById('btnRecord').classList.add('recording');
            document.getElementById('btnText').innerText = "Đang lắng nghe...";
            document.getElementById('micIcon').innerText = "🛑";
        };

        recognition.onend = () => {
            isRecording = false;
            document.getElementById('btnRecord').classList.remove('recording');
            document.getElementById('btnText').innerText = "Ấn để Trả lời";
            document.getElementById('micIcon').innerText = "🎤";
        };

        recognition.onresult = (event) => {
            const resultText = event.results[0][0].transcript;
            processResult(resultText);
        };

        recognition.onerror = (event) => {
            alert("Có lỗi xảy ra khi nhận diện giọng nói: " + event.error);
        };
    } else {
        alert("Trình duyệt của bạn không hỗ trợ Web Speech API. Hãy dùng Google Chrome hoặc Microsoft Edge.");
    }

    // Cập nhật giao diện câu hỏi
    function updateQuestion() {
        const currentQuestion = data[currentCat].questions[currentQ];
        document.getElementById('questionEng').innerText = currentQuestion.eng;
        document.getElementById('questionVie').innerText = currentQuestion.vie;
        document.getElementById('questionIndex').innerText = `${currentQ + 1}/${data[currentCat].questions.length}`;
        document.getElementById('resultSection').style.display = 'none';
        document.getElementById('audioCorrection').style.display = 'none';
    }

    function changeCategory() {
        currentCat = parseInt(document.getElementById('categorySelect').value);
        currentQ = 0;
        updateQuestion();
    }

    function nextQuestion() {
        if (currentQ < data[currentCat].questions.length - 1) {
            currentQ++;
            updateQuestion();
        }
    }

    function prevQuestion() {
        if (currentQ > 0) {
            currentQ--;
            updateQuestion();
        }
    }

    // Bật/tắt ghi âm
    function toggleRecording() {
        if (isRecording) {
            recognition.stop();
        } else {
            recognition.start();
        }
    }

    // Tính toán độ tương đồng chuỗi để chấm điểm % (Thuật toán Levenshtein đơn giản hóa)
    function calculateSimilarity(str1, str2) {
        const s1 = str1.toLowerCase().replace(/[.,\/#!$%\^&\*;:{}=\-_`~()?]/g,"").trim();
        const s2 = str2.toLowerCase().replace(/[.,\/#!$%\^&\*;:{}=\-_`~()?]/g,"").trim();
        
        if (s1 === s2) return 100;
        
        const words1 = s1.split(/\s+/);
        const words2 = s2.split(/\s+/);
        
        let matches = 0;
        words1.forEach(w => {
            if (words2.includes(w)) matches++;
        });
        
        const accuracy = (matches / Math.max(words1.length, words2.length)) * 100;
        return Math.round(accuracy);
    }

    // Xử lý và hiển thị kết quả chấm điểm
    function processResult(spokenText) {
        const targetText = data[currentCat].questions[currentQ].eng;
        const score = calculateSimilarity(spokenText, targetText);
        
        const resultSection = document.getElementById('resultSection');
        const scoreBadge = document.getElementById('scoreBadge');
        const transcriptText = document.getElementById('transcriptText');
        const audioCorrection = document.getElementById('audioCorrection');

        resultSection.style.display = 'block';
        transcriptText.innerText = spokenText;
        scoreBadge.innerText = `Độ chính xác: ${score}%`;

        // Đổi màu sắc badge theo số điểm đạt được
        scoreBadge.className = "score-badge";
        if (score >= 85) {
            scoreBadge.classList.add('score-high');
            audioCorrection.style.display = 'none'; // Đạt điểm cao thì không cần hiện file nghe sửa lỗi
        } else if (score >= 50) {
            scoreBadge.classList.add('score-med');
            audioCorrection.style.display = 'flex'; // Hiện thanh nghe mẫu sửa lỗi gọn gàng
        } else {
            scoreBadge.classList.add('score-low');
            audioCorrection.style.display = 'flex'; // Hiện thanh nghe mẫu sửa lỗi gọn gàng
        }
    }

    // Phát âm mẫu chuẩn Anh - Mỹ bằng Text-to-Speech tích hợp sẵn
    function playNativeAudio() {
        const targetText = data[currentCat].questions[currentQ].eng;
        const utterance = new SpeechSynthesisUtterance(targetText);
        
        // Cấu hình giọng đọc chuẩn Mỹ
        utterance.lang = 'en-US';
        
        // Tìm và chọn giọng chuẩn Mỹ nếu có sẵn trên hệ thống
        const voices = window.speechSynthesis.getVoices();
        const usVoice = voices.find(voice => voice.lang === 'en-US' && voice.name.includes('Google'));
        if (usVoice) utterance.voice = usVoice;

        window.speechSynthesis.speak(utterance);
    }

    // Chạy tải câu hỏi đầu tiên khi load trang
    updateQuestion();
    // Nạp danh sách giọng nói dự phòng cho Text-to-Speech
    if (typeof speechSynthesis !== 'undefined' && speechSynthesis.onvoiceschanged !== undefined) {
        speechSynthesis.onvoiceschanged = () => {};
    }
</script>

</body>
</html>
