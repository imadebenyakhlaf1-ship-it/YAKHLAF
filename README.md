# YAKHLAF
from selenium import webdriver from selenium.webdriver.chrome.service import Service from webdriver_manager.chrome import ChromeDriverManager import time import requests  TELEGRAM_TOKEN = "PUT_YOUR_TOKEN" CHAT_ID = "PUT_YOUR_CHAT_ID"  def send_telegram(msg):     url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage" 
