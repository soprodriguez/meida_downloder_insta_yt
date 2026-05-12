# Media Downloader (Instagram & YouTube) - Python GUI

## Description

This project is a Python-based graphical application that allows users to download media from two platforms: Instagram and YouTube. Through a simple interface, users can choose to download an Instagram profile picture or a YouTube video.

The app dynamically updates based on the selected option and provides user-friendly messages for successful downloads or errors.

## Features

* Download Instagram profile pictures by username
* Download YouTube videos in high resolution
* Switch between Instagram and YouTube modes using radio buttons
* Dynamic interface updates based on selection
* Input validation and error handling
* Success and error pop-up notifications
* Automatic file renaming and folder cleanup

## Technologies Used

* **Python**
* **tkinter** (for GUI development)
* **instaloader** (for downloading Instagram profile pictures)
* **pytube** (for downloading YouTube videos)
* **os** (for file handling and renaming)

## Requirements

* Python installed on your system
* tkinter (comes pre-installed with most Python distributions)
* instaloader
* pytube

## Installation

Install the required libraries using pip:

```id="media123"
pip install instaloader pytube
```

## How to Run the Program

1. Save the code in a Python file (e.g., `media_downloader.py`).
2. Open your terminal or IDE.
3. Run the program:

   ```
   python media_downloader.py
   ```
4. Select:

   * **Instagram** → Enter a username
   * **YouTube** → Enter a video URL
5. Click the download button to save the media.

## Example Usage

* Instagram:

  * Input: `nasa`
  * Output: `nasa_profile_pic.jpg`

* YouTube:

  * Input: YouTube video URL
  * Output: Video downloaded in highest resolution

## Notes

* Internet connection is required for both Instagram and YouTube downloads.
* Instagram downloads profile pictures only.
* YouTube downloads videos in the highest available resolution.
* Files are saved in the current project directory.
* This project demonstrates GUI development, API usage, and file handling in Python.

## Future Improvements

* Add download progress bar
* Allow video format selection (MP4, audio only, etc.)
* Add file location selection
* Improve UI design
