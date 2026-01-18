<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>城际出行&代驾服务平台</title>
    <link rel="stylesheet" href="css/leaflet.css" />
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        body {
            display: flex;
            flex-direction: column;
            height: 100vh;
        }
        .header {
            background: #2c3e50;
            color: white;
            padding: 15px;
            text-align: center;
        }
        .tab-container {
            display: flex;
            background: #34495e;
        }
        .tab-btn {
            flex: 1;
            padding: 12px;
            border: none;
            background: transparent;
            color: white;
            font-size: 16px;
            cursor: pointer;
        }
        .tab-btn.active {
            background: #1abc9c;
        }
        .tab-content {
            flex: 1;
            display: none;
            padding: 20px;
            overflow: hidden;
        }
        .tab-content.active {
            display: flex;
            gap: 20px;
        }
        .map-container {
            flex: 2;
            height: 100%;
            border: 1px solid #ddd;
        }
        #intercityMap, #driveMap {
            width: 100%;
            height: 100%;
        }
        .form-container {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        input, select, button {
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
        }
        button {
            background: #1abc9c;
            color: white;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background: #16a085;
        }
        .waypoint-item {
            display: flex;
            gap: 10px;
            align-items: center;
        }
        .waypoint-item button {
            background: #e74c3c;
            padding: 5px 10px;
        }
        #priceResult, #driverCode, #receiveCode {
            padding: 10px;
            background: #f8f9fa;
            border-radius: 5px;
            margin-top: 10px;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>城际出行&代驾服务平台</h1>
    </div>

    <div class="tab-container">
        <button class="tab-btn active" onclick="switchTab('intercity')">城际出行</button>
        <button class="tab-btn" onclick="switchTab('drive')">代驾服务</button>
        <button class="tab-btn" onclick="switchTab('driver')">司机入驻</button>
    </div>

    <!-- 城际出行标签页 -->
    <div class="tab-content active" id="intercity">
        <div class="map-container">
            <div id="intercityMap"></div>
        </div>
        <div class="form-container">
            <h3>发布城际行程</h3>
            <input type="text" id="startPoint" placeholder="起点A">
            <input type="text" id="endPoint" placeholder="终点B">
            <input type="number" id="abPrice" placeholder="A-B固定价格（元）">
            <div>
                <button onclick="addWaypoint()">添加途径上车点</button>
                <button onclick="autoAddWaypoint()">自动定位途径点</button>
                <div id="waypointList"></div>
            </div>
            <input type="number" id="extraPrice" placeholder="额外里程单价（元/公里）" value="1.2">
            <button onclick="calculatePrice()">计算最终价格</button>
            <div id="priceResult">请输入信息计算价格</div>
            <button onclick="publishTrip()">发布行程</button>
            <div id="receiveCode" class="hidden">司机收款码：<br>< img src="" alt="收款码" style="width: 150px; margin-top: 10px;"></div>
        </div>
    </div>

    <!-- 代驾服务标签页 -->
    <div class="tab-content" id="drive">
        <div class="map-container">
            <div id="driveMap"></div>
        </div>
        <div class="form-container">
            <h3>呼叫代驾</h3>
            <button onclick="wxLocation()">微信授权定位</button>
            <input type="text" id="driveAddr" placeholder="当前定位地址" readonly>
            <input type="text" id="driveDest" placeholder="目的地">
            <button onclick="callDriver()">呼叫司机</button>
            <div id="callResult">等待司机接单...</div>
        </div>
    </div>

    <!-- 司机入驻标签页 -->
    <div class="tab-content" id="driver">
        <div class="form-container" style="margin: 0 auto; max-width: 500px;">
            <h3>司机入驻（需邀请码）</h3>
            <input type="text" id="driverName" placeholder="司机姓名">
            <input type="text" id="driverPhone" placeholder="联系电话">
            <input type="text" id="inviteCode" placeholder="输入邀请码">
            <input type="file" id="codeImg" accept="image/*" placeholder="上传收款码">
            <button onclick="checkInviteCode()">验证入驻</button>
            <div id="driverCode"></div>
        </div>
    </div>

    <script src="js/leaflet.js"></script>
    <script>
        // 全局变量
        let intercityMap, driveMap;
        let waypointCount = 0;
        const INVITE_CODE = "134567"; // 管理员指定邀请码

        // 切换标签页
        function switchTab(tabName) {
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
            event.target.classList.add('active');
            document.getElementById(tabName).classList.add('active');
            // 初始化对应地图
            if (tabName === 'intercity' && !intercityMap) initIntercityMap();
            if (tabName === 'drive' && !driveMap) initDriveMap();
        }

        // 初始化城际出行离线地图
        function initIntercityMap() {
            intercityMap = L.map('intercityMap').setView([30.0, 120.0], 12); // 默认中心点，需根据离线瓦片调整
            // 加载离线地图瓦片（瓦片路径需自行匹配）
            L.tileLayer('./offline-tiles/{z}/{x}/{y}.png', {
                minZoom: 8,
                maxZoom: 15,
                tms: true // 部分瓦片库需要开启tms
            }).addTo(intercityMap);
            // 地图点击事件：获取点击点坐标
            intercityMap.on('click', function(e) {
                const latlng = e.latlng;
                L.marker(latlng).addTo(intercityMap).bindPopup(`坐标：${latlng.lat.toFixed(6)}, ${latlng.lng.toFixed(6)}`).openPopup();
            });
        }

        // 初始化代驾离线地图
        function initDriveMap() {
            driveMap = L.map('driveMap').setView([30.0, 120.0], 12);
            L.tileLayer('./offline-tiles/{z}/{x}/{y}.png', {
                minZoom: 8,
                maxZoom: 15,
                tms: true
            }).addTo(driveMap);
        }

        // 添加自定义途径点
        function addWaypoint() {
            waypointCount++;
            const waypointItem = document.createElement('div');
            waypointItem.className = 'waypoint-item';
            waypointItem.innerHTML = `
                <input type="text" id="waypoint${waypointCount}" placeholder="途径上车点${waypointCount}">
                <button onclick="removeWaypoint(this)">删除</button>
            `;
            document.getElementById('waypointList').appendChild(waypointItem);
        }

        // 删除途径点
        function removeWaypoint(el) {
            el.parentElement.remove();
        }

        // 自动定位途径点（模拟：地图点击选点）
        function autoAddWaypoint() {
            alert("请在左侧地图点击选择自动途径点");
            intercityMap.once('click', function(e) {
                waypointCount++;
                const latlng = e.latlng;
                const waypointItem = document.createElement('div');
                waypointItem.className = 'waypoint-item';
                waypointItem.innerHTML = `
                    <input type="text" id="waypoint${waypointCount}" value="自动点(${latlng.lat.toFixed(6)}, ${latlng.lng.toFixed(6)})" readonly>
                    <button onclick="removeWaypoint(this)">删除</button>
                `;
                document.getElementById('waypointList').appendChild(waypointItem);
            });
        }

        // 计算价格：A-B固定价 + 额外里程*1.2
        function calculatePrice() {
            const abPrice = parseFloat(document.getElementById('abPrice').value) || 0;
            const extraPrice = parseFloat(document.getElementById('extraPrice').value) || 1.2;
            // 模拟额外里程（实际需通过离线地图计算A1-A、B-Bn的距离）
            const extraDistance = 5; // 示例：额外5公里
            const totalPrice = abPrice + extraDistance * extraPrice;
            document.getElementById('priceResult').innerText = `最终价格：${totalPrice.toFixed(2)}元（A-B固定价+额外${extraDistance}公里*${extraPrice}元/公里）`;
        }

        // 发布行程（模拟展示司机收款码）
        function publishTrip() {
            const receiveCode = document.getElementById('receiveCode');
            receiveCode.classList.remove('hidden');
            // 实际需从后端获取司机上传的收款码
            receiveCode.querySelector('img').src = "https://via.placeholder.com/150x150?text=收款码示例";
        }

        // 代驾微信授权定位（模拟）
        function wxLocation() {
            // 实际需对接微信JS-SDK获取定位
            driveMap.once('click', function(e) {
                const latlng = e.latlng;
                document.getElementById('driveAddr').value = `定位点(${latlng.lat.toFixed(6)}, ${latlng.lng.toFixed(6)})`;
            });
            alert("请在左侧地图点击模拟微信定位");
        }

        // 呼叫代驾（模拟发送请求到后台）
        function callDriver() {
            const driveAddr = document.getElementById('driveAddr').value;
            const driveDest = document.getElementById('driveDest').value;
            if (!driveAddr || !driveDest) {
                alert("请先定位并填写目的地");
                return;
            }
            document.getElementById('callResult').innerText = `叫车请求已发送：${driveAddr} → ${driveDest}，等待司机接单...`;
            // 实际需通过AJAX发送请求到后端，后端推送给司机端
        }

        // 司机入驻验证邀请码
        function checkInviteCode() {
            const inviteCode = document.getElementById('inviteCode').value;
            const driverName = document.getElementById('driverName').value;
            const driverPhone = document.getElementById('driverPhone').value;
            const codeImg = document.getElementById('codeImg').files[0];
            if (!driverName || !driverPhone || !inviteCode || !codeImg) {
                document.getElementById('driverCode').innerText = "请填写所有信息并上传收款码";
                return;
            }
            if (inviteCode === INVITE_CODE) {
                document.getElementById('driverCode').innerText = `恭喜${driverName}，邀请码验证通过！入驻成功，收款码已保存`;
            } else {
                document.getElementById('driverCode').innerText = "邀请码错误，请联系管理员";
            }
        }

        // 初始化默认标签页地图
        window.onload = function() {
            initIntercityMap();
        }
    </script>
</body>
</html>