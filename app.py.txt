import streamlit as st
st.title("Login Page")
# Predefined username & password (for demo only)
USER = "admin"
PASS = "1234"
username = st.text_input("Username")
password = st.text_input("Password", type="password")
if st.button("Login"):
    if username == USER and password == PASS:
        st.success("Login Successful 🎉")
        st.write("Welcome to your dashboard!")
    else:
        st.error("Invalid username or password")