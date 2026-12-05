## ✈️ Airline Demand & Booking Channel Intelligence
## Overview

Airlines operate in a highly competitive environment where understanding travel demand, route performance, and customer booking behaviour is essential for effective decision-making. This project analyses a dataset of 50,000 flight records to uncover patterns in airline activity, route demand, seasonal travel trends, and booking channel effectiveness.

Using a combination of SQL and Python, the project transforms operational flight data into actionable business insights that can support capacity planning, network optimisation, revenue strategies, and customer engagement initiatives.

By integrating database querying, exploratory analysis, and data visualisation, this project demonstrates the practical application of analytics techniques commonly used in aviation and commercial intelligence functions.

## Project Objectives

The project aims to explore how airlines can leverage operational and booking data to better understand demand patterns and business performance.

The analysis focuses on:

Assessing airline activity and passenger demand levels
Identifying routes with the highest booking volumes
Understanding seasonal fluctuations in travel demand
Evaluating booking channel effectiveness
Generating business-driven recommendations from data insights

## Business Questions

The analysis is designed to answer several commercially relevant questions:

Airline Activity
Which airlines generate the highest number of flight records?
Which airlines account for the highest volume of booked seats?
Route Performance
Which origin-destination routes experience the strongest demand?
What routes may require additional capacity planning?
Seasonal Travel Patterns
Which months generate the greatest travel demand?
How does demand vary across seasons?
Booking Channel Effectiveness
Which sales channels contribute the most bookings?
How significant are digital booking platforms compared with traditional channels?
Tools and Technologies
SQL & Database Tools
SQL (SQLite)
DB Browser for SQLite
Python Analytics Stack
Python
Pandas
Matplotlib
Seaborn
Project Management
GitHub
Markdown Documentation
Dataset Description

## The dataset contains approximately 50,000 flight records and includes operational, commercial, and customer-related information.

Flight Information
Airline
Aircraft type
Origin airport
Destination airport
Flight date
Route distance
Flight duration
Demand and Capacity Metrics
Seat capacity
Booked seats
Occupancy levels
Overbooking indicators
Revenue and Booking Information
Ticket prices
Ticket classes
Booking channels
Booking types
Customer Insights
Loyalty programme status
Customer activity indicators
External Factors
Seasonal classifications
Weather conditions
Economic indicators
Important Note

Each record in the dataset represents a flight-level observation rather than an individual passenger booking or ticket transaction.

As a result, flight volume should not be interpreted as passenger volume. The analysis focuses on patterns within the available flight records.

## Analytical Approach

The project follows a structured analytics workflow:

1. Data Exploration

SQL queries were used to inspect the database structure, validate available fields, and understand the overall characteristics of the dataset.

2. Airline Performance Analysis

Flight volume and booked-seat demand were evaluated to identify the strongest-performing airlines.

3. Route Demand Analysis

Origin-to-destination routes were analysed to determine which routes generated the greatest booking demand.

4. Seasonal Trend Analysis

Monthly and seasonal travel patterns were examined to identify periods of peak demand.

5. Booking Channel Analysis

Python was used to aggregate booking-channel performance metrics and create visualisations highlighting customer booking preferences.

6. Business Insight Development

## Analytical findings were translated into recommendations relevant to airline operations and commercial strategy.

Project Structure
Plain Text
flight-demand-booking-intelligence/
│
├── data/
│ ├── flight_demand.csv
│ └── flight_demand.db
│
├── sql/
│ ├── 01_database_exploration.sql
│ ├── 02_airline_analysis.sql
│ ├── 03_route_demand.sql
│ └── 04_seasonal_demand.sql
│
├── scripts/
│ └── booking_channel_analysis.py
│
├── visualisations/
│ ├── 05_booking_channels.png
│ └── q5_booking_channels.csv
│
├── requirements.txt
└── README.md

## Key Insights
Airline Demand Performance

The analysis highlighted notable differences between operational activity and demand performance.

Emirates generated the highest number of flight records.
United Airlines recorded the highest number of booked seats, exceeding 1.5 million seats.

This finding demonstrates that a higher volume of flights does not necessarily translate into higher passenger demand.

Route Demand Analysis

Several international routes consistently generated strong booking activity.

## Top-performing routes included:

Los Angeles → Bangkok
Sydney → Dubai
Dubai → London
Toronto → Amsterdam
Tokyo → Los Angeles

Among the analysed routes, Los Angeles → Bangkok recorded the highest booked-seat demand.

These routes represent potential focus areas for network planning, aircraft allocation, and revenue optimisation efforts.

Seasonal Demand Patterns

Travel demand varied significantly throughout the year.

## Key findings include:

July recorded the highest monthly booked-seat demand.
December generated the second-highest monthly demand.
Summer produced the greatest number of flight records.
Autumn generated the highest overall booked-seat demand.

These results highlight the importance of evaluating both flight activity and passenger demand when planning resources and schedules.

Booking Channel Performance

Digital booking channels dominated customer booking activity.

Booking Channel	Flight Records	Total Booked Seats
Website	22,347	4,678,435
App	14,982	3,141,863
Agent	7,606	1,601,378
Corporate	5,065	1,060,952

The Website emerged as the strongest-performing channel across both booking volume and total booked seats.

The App ranked second, reinforcing the growing importance of digital self-service channels within the customer booking journey.

## Business Recommendations
Enhance Capacity Planning

Airlines should evaluate both flight volume and booked-seat demand when making operational and fleet allocation decisions.

Prioritise High-Demand Routes

Routes demonstrating sustained demand should be closely monitored for potential frequency increases or aircraft upgrades.

Improve Seasonal Forecasting

Historical demand patterns can help support more accurate scheduling, staffing, and resource planning decisions.

Strengthen Digital Channels

Given the strong performance of Website and App bookings, airlines should continue investing in digital customer experiences and conversion optimisation initiatives.
