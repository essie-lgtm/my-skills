# 每日待发货订单查询

查询 ShowZ 和 Gundamit 两个店铺的"Waiting for shipping"订单数量，自动汇总报告。

## 执行步骤

请按顺序运行以下三条 Bash 命令：

### 第一步：登录 ERP，获取 session cookie

```bash
source /Users/shuyami/skills/.erp-config
curl -s -c /tmp/cm_cookies.txt -b /tmp/cm_cookies.txt \
  -X POST "${ERP_URL}/admin/j_spring_security_check" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Referer: ${ERP_URL}/admin/login.htm" \
  -H "User-Agent: Mozilla/5.0" \
  --data-urlencode "j_username=${ERP_USER}" \
  --data-urlencode "j_password=${ERP_PASS}" \
  -L -o /dev/null -w "%{url_effective}"
```

输出包含 `/admin/index.htm` 说明登录成功。

### 第二步：查询两个店铺的订单状态

```bash
source /Users/shuyami/skills/.erp-config
SHOWZ=$(curl -s -c /tmp/cm_cookies.txt -b /tmp/cm_cookies.txt \
  -X POST "${ERP_URL}/admin/gundamit/platform/order/getOrderStatus.json" \
  -H "X-Requested-With: XMLHttpRequest" \
  --data "shopPlatform=showz&mainStatus=3&sampleStatus=0&integralStatus=2")

GUNDAMIT=$(curl -s -c /tmp/cm_cookies.txt -b /tmp/cm_cookies.txt \
  -X POST "${ERP_URL}/admin/gundamit/platform/order/getOrderStatus.json" \
  -H "X-Requested-With: XMLHttpRequest" \
  --data "shopPlatform=gundamit&mainStatus=3&sampleStatus=0&integralStatus=2")

echo "ShowZ raw:    $SHOWZ"
echo "Gundamit raw: $GUNDAMIT"
```

### 第三步：提取数字并汇总

```bash
SHOWZ_N=$(echo "$SHOWZ" | python3 -c "import sys,json; print(json.load(sys.stdin)['dataObject']['waitingForTracking'])")
GUNDAMIT_N=$(echo "$GUNDAMIT" | python3 -c "import sys,json; print(json.load(sys.stdin)['dataObject']['waitingForTracking'])")
TOTAL=$((SHOWZ_N + GUNDAMIT_N))
DATE=$(date '+%Y-%m-%d %H:%M')

echo ""
echo "📦 待发货订单汇总（${DATE}）"
echo "─────────────────────────────"
printf "  %-12s 待发货：%s 单\n" "ShowZ" "$SHOWZ_N"
printf "  %-12s 待发货：%s 单\n" "Gundamit" "$GUNDAMIT_N"
echo "─────────────────────────────"
echo "  合计待发货：${TOTAL} 单"
```

## 一键运行版本（合并以上三步）

直接让我运行下面这段命令即可：

```bash
source /Users/shuyami/skills/.erp-config && \
curl -s -c /tmp/cm_cookies.txt -b /tmp/cm_cookies.txt \
  -X POST "${ERP_URL}/admin/j_spring_security_check" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "j_username=${ERP_USER}" \
  --data-urlencode "j_password=${ERP_PASS}" \
  -L -o /dev/null && \
SHOWZ=$(curl -s -c /tmp/cm_cookies.txt -b /tmp/cm_cookies.txt \
  -X POST "${ERP_URL}/admin/gundamit/platform/order/getOrderStatus.json" \
  -H "X-Requested-With: XMLHttpRequest" --data "shopPlatform=showz&mainStatus=3&sampleStatus=0&integralStatus=2") && \
GUNDAMIT=$(curl -s -c /tmp/cm_cookies.txt -b /tmp/cm_cookies.txt \
  -X POST "${ERP_URL}/admin/gundamit/platform/order/getOrderStatus.json" \
  -H "X-Requested-With: XMLHttpRequest" --data "shopPlatform=gundamit&mainStatus=3&sampleStatus=0&integralStatus=2") && \
python3 - <<'PY'
import json, os, subprocess
showz_raw = subprocess.check_output("echo $SHOWZ", shell=True, env={**os.environ}).decode()
gundamit_raw = subprocess.check_output("echo $GUNDAMIT", shell=True, env={**os.environ}).decode()
PY
```

> 注：因为 shell 变量跨不了 heredoc，实际运行时请让 Claude 直接执行 Bash 工具，它会处理好变量传递。

## 备注

- **配置文件**：`/Users/shuyami/skills/.erp-config`（权限 600，仅本用户可读）
- **Cookie 缓存**：保存在 `/tmp/cm_cookies.txt`，重启后需重新登录
- **关键 API**：`/admin/gundamit/platform/order/getOrderStatus.json`
- **字段名**：`waitingForTracking` 对应页面上的"Waiting for shipping"
