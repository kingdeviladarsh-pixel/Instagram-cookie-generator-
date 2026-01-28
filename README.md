import requests
import random
import string
import time
import json
import os
from datetime import datetime

# --- CONFIGURATION ---
CREDIT = "@kingdeviladarsh"
IG_APP_ID = '936619743392459' 
ASBD_ID = '359341'
USER_AGENT = 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/142.0.0.0 Safari/537.36'
IMAGE_URL = "https://i.ibb.co/1JJftbJB/hellio.jpg"

# --- TELEGRAM SETTINGS ---
# I have inserted your specific token and ID here
TELEGRAM_TOKEN = "8509190935:AAGlMMvJLYzF2LbisEy1CIsbsxgHkmt3IrU"
TELEGRAM_CHAT_ID = "5822134203"
EMAILS_FILE = "emails.txt"

def to_bold(text):
    chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
    bold_chars = "𝗔𝗕𝗖𝗗𝗘𝗙𝗚𝗛𝗜𝗝𝗞𝗟𝗠𝗡𝗢𝗣𝗤𝗥𝗦𝗧𝗨𝗩𝗪𝗫𝗬𝗭𝗮𝗯𝗰𝗱𝗲𝗳𝗴𝗵𝗶𝗷𝗸𝗹𝗺𝗻𝗼𝗽𝗾𝗿𝘀𝘁𝘂𝘃𝘄𝘅𝘆𝘇"
    mapping = str.maketrans(chars, bold_chars)
    return text.translate(mapping)

def test_telegram_connection():
    """Tests the bot token at startup"""
    print("📡 Testing Telegram Connection...", end=" ")
    url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/getMe"
    try:
        resp = requests.get(url).json()
        if resp.get("ok"):
            print("✅ Token is Valid!")
            # Try sending a test message
            send_msg_url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"
            test_payload = {"chat_id": TELEGRAM_CHAT_ID, "text": "🤖 <b>Bot Connected Successfully!</b>", "parse_mode": "HTML"}
            msg_resp = requests.post(send_msg_url, json=test_payload).json()
            if msg_resp.get("ok"):
                print("✅ Test Message Sent! Check your Telegram.")
            else:
                print(f"\n❌ Token valid, but cannot message you. DID YOU START THE BOT?\nError: {msg_resp.get('description')}")
        else:
            print(f"\n❌ Invalid Token. Error: {resp.get('description')}")
    except Exception as e:
        print(f"\n❌ Connection Error: {e}")

def send_credentials_to_telegram(username, password, cookies):
    """Sends User, Pass, and Cookies to Telegram"""
    msg = f"""
✅ <b>ACCOUNT CREATED</b>
━━━━━━━━━━━━━━━━━━
👤 <b>User:</b> <code>{username}</code>
🔑 <b>Pass:</b> <code>{password}</code>

🍪 <b>Cookies:</b>
<pre>{cookies}</pre>
━━━━━━━━━━━━━━━━━━
"""
    url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"
    payload = {
        "chat_id": TELEGRAM_CHAT_ID,
        "text": msg,
        "parse_mode": "HTML"
    }
    try:
        resp = requests.post(url, json=payload)
        if resp.status_code == 200:
            print("✅ Credentials sent to Telegram.")
        else:
            print(f"⚠️ Telegram Send Failed: {resp.text}")
    except Exception as e:
        print(f"⚠️ Network Error sending to Telegram: {e}")

class UltimateInstagramBot:
    def __init__(self):
        self.session = requests.Session()
        self.csrf_token = ""
        self.mid = ""
        self.user_id = ""
        
        self.session.headers.update({
            'Accept': '*/*',
            'Accept-Language': 'en-GB,en-US;q=0.9,en;q=0.8',
            'Content-Type': 'application/x-www-form-urlencoded',
            'Origin': 'https://www.instagram.com',
            'Referer': 'https://www.instagram.com/',
            'Sec-Ch-Ua': '"Chromium";v="142", "Google Chrome";v="142", "Not_A Brand";v="99"',
            'Sec-Ch-Ua-Mobile': '?0',
            'Sec-Ch-Ua-Platform': '"macOS"',
            'User-Agent': USER_AGENT,
            'X-Asbd-Id': ASBD_ID,
            'X-Ig-App-Id': IG_APP_ID,
            'X-Instagram-Ajax': '1030728901',
            'X-Requested-With': 'XMLHttpRequest',
        })

    def init_session(self):
        try:
            resp = self.session.get("https://www.instagram.com/")
            self.csrf_token = resp.cookies.get('csrftoken', '')
            self.mid = resp.cookies.get('mid', '')
            if not self.csrf_token:
                self.csrf_token = self.session.cookies.get_dict().get('csrftoken', '')
            self.session.headers.update({'X-Csrftoken': self.csrf_token})
            return True
        except Exception:
            return False

    def update_headers(self):
        self.csrf_token = self.session.cookies.get('csrftoken', self.csrf_token)
        self.session.headers.update({'X-Csrftoken': self.csrf_token})

    def register_account(self, email):
        if not self.init_session(): return False

        print(f"\n--- {to_bold('PROCESSING')} {email} ---")
        
        username = "".join(random.choices(string.ascii_lowercase, k=8)) + str(random.randint(100, 999))
        password = "".join(random.choices(string.ascii_letters + string.digits + "!@#$", k=12))
        first_name = username.title()
        
        timestamp = int(datetime.now().timestamp())
        enc_password = f"#PWD_INSTAGRAM_BROWSER:0:{timestamp}:{password}"

        # Attempt
        payload = {
            "enc_password": enc_password, "email": email, "username": username,
            "first_name": first_name, "client_id": self.mid, "opt_into_one_tap": "false",
            "seamless_login_enabled": "1"
        }
        
        try:
            resp = self.session.post("https://www.instagram.com/accounts/web_create_ajax/attempt/", data=payload)
            if "fail" in resp.text:
                print("❌ IP Blocked on Attempt.")
                return False
        except: return False

        # Send Code
        self.session.post("https://i.instagram.com/api/v1/accounts/send_verify_email/", data={"device_id": self.mid, "email": email})
        
        print(f"✅ Code sent to {email}")
        try:
            code = input(f"Enter OTP Code for {email}: ").strip()
        except KeyboardInterrupt:
            print("\nSkipping...")
            return False

        # Verify
        resp_code = self.session.post("https://i.instagram.com/api/v1/accounts/check_confirmation_code/", data={"code": code, "device_id": self.mid, "email": email})
        if "signup_code" not in resp_code.text:
            print(f"❌ Verification Failed.")
            return False
        
        signup_code = resp_code.json().get("signup_code")

        # Finalize
        final_data = {
            "enc_password": enc_password, "email": email, "username": username, "first_name": first_name,
            "month": random.randint(1, 12), "day": random.randint(1, 28), "year": random.randint(1995, 2000),
            "client_id": self.mid, "seamless_login_enabled": "1", "tos_version": "row", "force_sign_up_code": signup_code
        }
        
        final_resp = self.session.post("https://www.instagram.com/accounts/web_create_ajax/", data=final_data)
        
        if "user_id" in final_resp.text or final_resp.status_code == 200:
            print("✅ Account Created. Logging in...")
            if self.force_login(username, password):
                self.user_id = self.session.cookies.get("ds_user_id")
                
                # --- FULL SETUP ---
                self.convert_to_professional()
                self.update_bio(first_name, username)
                self.upload_post()
                
                # Report & Send
                cookies_str = "; ".join([f"{k}={v}" for k, v in self.session.cookies.get_dict().items()])
                self.print_success(username, password)
                
                # SEND TO TELEGRAM
                send_credentials_to_telegram(username, password, cookies_str)
                
                return True
        return False

    def force_login(self, username, password):
        time.sleep(2)
        timestamp = int(datetime.now().timestamp())
        enc_password = f"#PWD_INSTAGRAM_BROWSER:0:{timestamp}:{password}"
        login_data = {'enc_password': enc_password, 'username': username, 'queryParams': '{}', 'optIntoOneTap': 'false'}
        self.session.post("https://www.instagram.com/accounts/login/ajax/", data=login_data)
        return bool(self.session.cookies.get("sessionid"))

    def convert_to_professional(self):
        print(f"   Converting to Professional...")
        self.update_headers()
        data = { 'category_id': '2700', 'create_business_id': 'true', 'entry_point': 'ig_web_settings', 'set_public': 'true', 'should_bypass_contact_check': 'true', 'should_show_category': '0', 'to_account_type': '3', 'jazoest': '22689' }
        self.session.post('https://www.instagram.com/api/v1/business/account/convert_account/', data=data)

    def update_bio(self, first_name, username):
        print(f"   Updating Bio...")
        self.update_headers()
        data = { 'biography': "Official Account | Created by Bot 🤖", 'chaining_enabled': 'on', 'external_url': '', 'first_name': first_name, 'username': username, 'jazoest': '22689' }
        self.session.post('https://www.instagram.com/api/v1/web/accounts/edit/', data=data)

    def upload_post(self):
        print(f"   Posting Image...")
        try:
            img_data = requests.get(IMAGE_URL).content
            timestamp = int(time.time() * 1000)
            upload_id = str(timestamp)
            
            url = f'https://i.instagram.com/rupload_igphoto/fb_uploader_{upload_id}'
            headers = self.session.headers.copy()
            headers.update({ 'x-entity-length': str(len(img_data)), 'x-entity-name': f'fb_uploader_{upload_id}', 'x-instagram-rupload-params': json.dumps({"media_type": 1, "upload_id": upload_id, "upload_media_height": 1080, "upload_media_width": 1080}), 'content-type': 'image/jpeg' })
            
            self.session.post(url, data=img_data, headers=headers)
            self.update_headers()
            config_url = 'https://www.instagram.com/api/v1/media/configure/'
            config_data = {'caption': 'Hello World! #new #instagram', 'upload_id': upload_id, 'source_type': 'library', 'disable_comments': '0', 'jazoest': '22689'}
            self.session.post(config_url, data=config_data)
        except: pass

    def print_success(self, username, password):
        print("\n" + to_bold("ACCOUNT SETUP COMPLETE"))
        print(f"{to_bold('User')} ▸ {username}")
        print(f"{to_bold('Pass')} ▸ {password}")
        print(f"{to_bold('SENT TO TELEGRAM ✅')}")

if __name__ == "__main__":
    # RUN TEST ON STARTUP
    test_telegram_connection()

    if not os.path.exists(EMAILS_FILE):
        print(f"❌ Error: {EMAILS_FILE} not found!")
    else:
        with open(EMAILS_FILE, "r") as f:
            emails = [line.strip() for line in f.readlines() if line.strip()]

        print(f"📂 Loaded {len(emails)} emails from file.")
        
        for email in emails:
            bot = UltimateInstagramBot()
            success = bot.register_account(email)
            
            if success:
                print("✅ Waiting 30s...")
                time.sleep(30)
            else:
                print("❌ Failed. Moving to next...")
                time.sleep(5)
