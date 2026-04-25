# API Integration with React UI – README

## Project Overview

This lab activity is a demonstration on how to integrate an external API into a React application. The application fetches user data from an online API and displays it dynamically through the UI.

The main goal of this lab activity is to attain better understanding on how React handles asynchronous operations, manages state, and renders data taken from external sources.

## Features Implemented

- Fetching data from an external API using the fetch() method
- Managing component state using useState
- Handling side effects using useEffect
- Displaying dynamic data using reusable components
- Basic error handling and loading state implementation
- Simple CSS styling for better presentation

## Technologies Used

- React (Functional Components)
- JavaScript (ES6)
- HTML/CSS
- Fetch API

## API Used

The application uses the following mock API:

https://jsonplaceholder.typicode.com/users

This API provides sample user data including names and email addresses.

## Project Structure

src/
│── App.js → Main component (handles API fetching)
│── User.js → Reusable component for displaying user data
│── App.css → Styling for the application

## How It Works

1. When the application loads, the useEffect hook triggers a data fetch request to the API.
2. While the data is being fetched, a loading message is displayed.
3. Once the data is successfully retrieved, it is stored in the users state.
4. The application maps through the users array and displays each user using the User component.
5. If an error occurs during fetching, an error message is shown instead.

## Challenges Encountered

The overall main challenge encountered while doing this lab activity was handling asynchronous data fetching properly. Initially, there were issues with rendering data before it was fully loaded, which caused errors in the UI.

## Solutions

To solve these issues:

- Implemented a loading state to ensure the UI waits for data before rendering
- Used try-catch blocks to handle potential errors during API calls
- Used a key prop when rendering lists to avoid React warnings
