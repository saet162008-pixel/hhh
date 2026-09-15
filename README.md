<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>CSS Visual Design</title>

    <style>
        /* Universal Selector */
        * {
            box-sizing: border-box;
        }

        /* Element Selector */
        body {
            margin: 0;
            min-height: 100vh;
            padding: 18px;

            display: flex;
            justify-content: center;
            align-items: center;

            background-color: rgba(0, 0, 0, 0.9);
            font-family: Arial, sans-serif;
        }

        /* Class Selector */
        .course-card {
            width: 500px;
            max-width: 100%;
            overflow: hidden;

            border: 1px solid #5a416a;
            border-radius: 22px;
            background-color: #522c67;

            box-shadow: 0 18px 40px rgba(0, 0, 0, 0.28);
        }

        /* ផ្នែក Gradient ខាងលើ */
        .card-header {
            height: 220px;

            display: flex;
            justify-content: center;
            align-items: center;

            background: linear-gradient(
                120deg,
                #646fed,
                #3d4ee3
            );
        }

        /* Child Selector */
        .card-header > h1 {
            margin: 0;
            padding: 15px;

            color: white;
            text-align: center;
            font-size: 30px;
            font-weight: bold;
        }

        /* Descendant Selector */
        .card-header h1 span {
            margin-right: 8px;
        }

        /* មាតិកាខាងក្រោម */
        .card-content {
            padding: 34px 31px 31px;
        }

        /* ស្លាក COURSE 08 */
        .course-number {
            display: inline-block;

            margin-bottom: 20px;
            padding: 9px 13px;

            border: 1px solid #4e4abd;
            border-radius: 22px;

            background-color: rgba(81, 75, 188, 0.25);
            color: #9296ff;

            font-size: 16px;
            font-weight: bold;
        }

        /* Grouping Selector */
        .course-title,
        .description {
            margin-top: 0;
        }

        .course-title {
            margin-bottom: 18px;

            color: white;
            font-size: 28px;
            font-weight: bold;
        }

        .description {
            margin-bottom: 27px;

            color: #c2c9d8;
            font-size: 20px;
            line-height: 1.7;
        }

        /* កន្លែងប៊ូតុង */
        .card-buttons {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
        }

        /* ប៊ូតុងទូទៅ */
        button {
            min-width: 127px;
            padding: 14px 22px;

            border-radius: 13px;

            font-family: Arial, sans-serif;
            font-size: 18px;
            font-weight: bold;

            cursor: pointer;
            transition: 0.3s;
        }

        /* ប៊ូតុង Enroll Now */
        .enroll-button {
            border: 1px solid #5849f5;

            background: linear-gradient(
                135deg,
                #6652f7,
                #4a37e9
            );

            color: white;

            box-shadow: 0 8px 22px rgba(82, 65, 240, 0.35);
        }

        .enroll-button:hover {
            transform: translateY(-3px);
            filter: brightness(1.15);
        }

        /* ប៊ូតុង Preview */
        .preview-button {
            border: 1px solid #695cff;
            background-color: transparent;
            color: #9295ff;
        }

        .preview-button:hover {
            transform: translateY(-3px);
            background-color: #695cff;
            color: white;
        }

        /* ID Selector */
        #course-name {
            letter-spacing: 0.3px;
        }

        /* Attribute Selector */
        button[type="button"] {
            outline: none;
        }

        button:focus {
            outline: 3px solid rgba(145, 149, 255, 0.3);
            outline-offset: 3px;
        }

        /* សម្រាប់ទូរស័ព្ទ */
        @media screen and (max-width: 520px) {
            body {
                padding: 15px;
            }

            .card-header {
                height: 180px;
            }

            .card-header > h1 {
                font-size: 24px;
            }

            .card-content {
                padding: 27px 23px;
            }

            .course-title {
                font-size: 24px;
            }

            .description {
                font-size: 17px;
            }

            .card-buttons {
                flex-direction: column;
            }

            button {
                width: 100%;
            }
        }
    </style>
</head>

<body>

    <article class="course-card">

        <header class="card-header">

            <h1 id="course-name">
                <span>🎨</span>
                CSS Visual Design
            </h1>

        </header>

        <div class="card-content">

            <span class="course-number">
                COURSE 08
            </span>

            <h2 class="course-title">
                Modern Web Interfaces
            </h2>

            <p class="description">
                Master borders, shadows, rounded corners,
                buttons, and visual cards for responsive
                applications.
            </p>

            <div class="card-buttons">

                <button
                    type="button"
                    class="enroll-button"
                >
                    Enroll Now
                </button>

                <button
                    type="button"
                    class="preview-button"
                >
                    Preview
                </button>

            </div>

        </div>

    </article>

</body>
</html>
