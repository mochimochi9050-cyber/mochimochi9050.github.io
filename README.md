<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>♡</title>
    <style>
        body {
            box-sizing: border-box;
        }
        
        *,
        *::after,
        *::before {
            padding: 0;
            margin: 0;
            box-sizing: border-box;
        }

        :root {
            --dark-color: #a9dafc;
        }

        body {
            display: flex;
            align-items: flex-end;
            justify-content: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #ffffff 0%, #f8f9fa 30%, #fef7ff 70%, #fff5f8 100%);
            overflow: hidden;
            perspective: 1000px;
        }

        .text {
            z-index: 999;
            position: absolute;
            color: white;
            top: 40%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            font-weight: bold;
            animation: pulseText 1.5s infinite alternate ease-in-out 3s;
        }

        @keyframes pulseText {
            0% {
                text-shadow: 0 0 5px #ffffff88, 0 0 10px #ffffff66, 0 0 15px #ffffff44;
                transform: translate(-50%, -50%) scale(1);
            }
            100% {
                text-shadow: 0 0 8px #ffffffaa, 0 0 15px #ffffff88, 0 0 20px #ffffff66;
                transform: translate(-50%, -50%) scale(1.05);
            }
        }

        .wrapper {
            height: 200px;
            width: 300px;
            background-color: #E66A80;
            position: relative;
            display: flex;
            justify-content: center;
            z-index: 0;
            margin: 20px auto;
        }

        .lid {
            position: absolute;
            height: 100%;
            width: 100%;
            top: 0;
            left: 0;
            border-right: 150px solid transparent;
            border-bottom: 100px solid transparent;
            border-left: 150px solid transparent;
            transform-origin: top;
            transition: transform 0.4s ease-in-out;
        }

        .lid.one {
            border-top: 100px solid #F28DA8;
            transform: rotateX(0deg);
            z-index: 3;
        }

        .lid.two {
            border-top: 100px solid #E66A80;
            transform: rotateX(90deg);
            z-index: 1;
        }

        .envelope {
            position: absolute;
            height: 100%;
            width: 100%;
            top: 0;
            left: 0;
            border-top: 100px solid transparent;
            border-right: 150px solid #FFD3DA;
            border-bottom: 100px solid #FFD3DA;
            border-left: 150px solid #FFC0CB;
            z-index: 3;
        }

        .letter {
          
            position: absolute;
            top: 0;
            width: 80%;
            height: 80%;
            background-color: #FFF5F7;
            border-radius: 15px;
            z-index: 2;
            transition: 0.5s;
            transform: translateY(0);
        }

        .letter p {
            text-align: center;
            font-size: 14px;
            margin-top: 30px;
            color: #D43F5E;
            font-weight: bold;
            padding: 0 10px;
        }

        .letter2 {
            position: absolute;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: #FFF5F7;
            border-radius: 0px;
            z-index: 0;
            transition: 0.5s;
            transform: translateY(0);
        }

        .letter2 p2 {
            text-align: center;
            font-size: 28px;
            margin-top: 30px;
            color: #D43F5E;
            font-weight: bold;
        }

        .buttons {
            margin-top: 20px;
        }

        button {
            background-color: #D43F5E;
            color: white;
            font-size: 16px;
            padding: 10px 15px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: 0.3s;
            margin: 5px;
        }

        button:hover {
            background-color: #B52E4C;
        }

        .open .lid.one {
            transform: rotateX(90deg);
            transition-delay: 0s;
        }

        .open .lid.two {
            transform: rotateX(180deg);
            transition-delay: 0.25s;
        }

        .open .letter {
            transform: translateY(-50px);
            transition-delay: 0.5s;
        }

        .read {
            transition: 0.5s;
            animation: white-space-collapse;
        }

        .night {
            position: fixed;
            left: 50%;
            top: 0;
            transform: translateX(-50%);
            width: 100%;
            height: 100%;
            filter: blur(0.1vmin);
            background-image: radial-gradient(
                ellipse at top,
                transparent 0%,
                var(--dark-color)
            ),
            radial-gradient(
                ellipse at bottom,
                var(--dark-color),
                rgba(145, 233, 255, 0.2)
            ),
            repeating-linear-gradient(
                220deg,
                rgb(0, 0, 0) 0px,
                rgb(0, 0, 0) 19px,
                transparent 19px,
                transparent 22px
            ),
            repeating-linear-gradient(
                189deg,
                rgb(0, 0, 0) 0px,
                rgb(0, 0, 0) 19px,
                transparent 19px,
                transparent 22px
            ),
            repeating-linear-gradient(
                148deg,
                rgb(0, 0, 0) 0px,
                rgb(0, 0, 0) 19px,
                transparent 19px,
                transparent 22px
            ),
            linear-gradient(90deg, rgb(0, 255, 250), rgb(240, 240, 240));
        }

        .flowers {
            position: relative;
            transform: scale(0.9);
        }

        .flower {
            position: absolute;
            bottom: 10vmin;
            transform-origin: bottom center;
            z-index: 10;
            --fl-speed: 0.8s;
        }

        .flower--1 {
            -webkit-animation: moving-flower-1 4s linear infinite;
            animation: moving-flower-1 4s linear infinite;
        }

        .flower--1 .flower__line {
            height: 40vmin;
            -webkit-animation-delay: 0.3s;
            animation-delay: 0.3s;
        }

        .flower--1 .flower__line__leaf--1 {
            -webkit-animation: blooming-leaf-right var(--fl-speed) 1.6s backwards;
            animation: blooming-leaf-right var(--fl-speed) 1.6s backwards;
        }

        .flower--1 .flower__line__leaf--2 {
            -webkit-animation: blooming-leaf-right var(--fl-speed) 1.4s backwards;
            animation: blooming-leaf-right var(--fl-speed) 1.4s backwards;
        }

        .flower--1 .flower__line__leaf--3 {
            -webkit-animation: blooming-leaf-left var(--fl-speed) 1.2s backwards;
            animation: blooming-leaf-left var(--fl-speed) 1.2s backwards;
        }

        .flower--1 .flower__line__leaf--4 {
            -webkit-animation: blooming-leaf-left var(--fl-speed) 1s backwards;
            animation: blooming-leaf-left var(--fl-speed) 1s backwards;
        }

        .flower--1 .flower__line__leaf--5 {
            -webkit-animation: blooming-leaf-right var(--fl-speed) 1.8s backwards;
            animation: blooming-leaf-right var(--fl-speed) 1.8s backwards;
        }

        .flower--1 .flower__line__leaf--6 {
            -webkit-animation: blooming-leaf-left var(--fl-speed) 2s backwards;
            animation: blooming-leaf-left var(--fl-speed) 2s backwards;
        }

        .flower--2 {
            left: 50%;
            transform: rotate(20deg);
            -webkit-animation: moving-flower-2 4s linear infinite;
            animation: moving-flower-2 4s linear infinite;
        }

        .flower--2 .flower__line {
            height: 40vmin;
            -webkit-animation-delay: 0.6s;
            animation-delay: 0.6s;
        }

        .flower--2 .flower__line__leaf--1 {
            -webkit-animation: blooming-leaf-right var(--fl-speed) 1.9s backwards;
            animation: blooming-leaf-right var(--fl-speed) 1.9s backwards;
        }

        .flower--2 .flower__line__leaf--2 {
            -webkit-animation: blooming-leaf-right var(--fl-speed) 1.7s backwards;
            animation: blooming-leaf-right var(--fl-speed) 1.7s backwards;
        }

        .flower--2 .flower__line__leaf--3 {
            -webkit-animation: blooming-leaf-left var(--fl-speed) 1.5s backwards;
            animation: blooming-leaf-left var(--fl-speed) 1.5s backwards;
        }

        .flower--2 .flower__line__leaf--4 {
            -webkit-animation: blooming-leaf-left var(--fl-speed) 1.3s backwards;
            animation: blooming-leaf-left var(--fl-speed) 1.3s backwards;
        }

        .flower--3 {
            left: 50%;
            transform: rotate(-15deg);
            -webkit-animation: moving-flower-3 4s linear infinite;
            animation: moving-flower-3 4s linear infinite;
        }

        .flower--3 .flower__line {
            -webkit-animation-delay: 0.9s;
            animation-delay: 0.9s;
        }

        .flower--3 .flower__line__leaf--1 {
            -webkit-animation: blooming-leaf-right var(--fl-speed) 2.5s backwards;
            animation: blooming-leaf-right var(--fl-speed) 2.5s backwards;
        }

        .flower--3 .flower__line__leaf--2 {
            -webkit-animation: blooming-leaf-right var(--fl-speed) 2.3s backwards;
            animation: blooming-leaf-right var(--fl-speed) 2.3s backwards;
        }

        .flower--3 .flower__line__leaf--3 {
            -webkit-animation: blooming-leaf-left var(--fl-speed) 2.1s backwards;
            animation: blooming-leaf-left var(--fl-speed) 2.1s backwards;
        }

        .flower--3 .flower__line__leaf--4 {
            -webkit-animation: blooming-leaf-left var(--fl-speed) 1.9s backwards;
            animation: blooming-leaf-left var(--fl-speed) 1.9s backwards;
        }

        .flower__leafs {
            position: relative;
            -webkit-animation: blooming-flower 2s backwards;
            animation: blooming-flower 2s backwards;
        }

        .flower__leafs--1 {
            -webkit-animation-delay: 1.1s;
            animation-delay: 1.1s;
        }

        .flower__leafs--2 {
            -webkit-animation-delay: 1.4s;
            animation-delay: 1.4s;
        }

        .flower__leafs--3 {
            -webkit-animation-delay: 1.7s;
            animation-delay: 1.7s;
        }

        .flower__leafs::after {
            content: "";
            position: absolute;
            left: 0;
            top: 0;
            transform: translate(-50%, -100%);
            width: 8vmin;
            height: 8vmin;
            background-color: #e73030;
            filter: blur(10vmin);
        }

        .flower__leaf {
            position: absolute;
            bottom: 0;
            left: 50%;
            width: 8vmin;
            height: 11vmin;
            border-radius: 51% 49% 47% 53%/44% 45% 55% 69%;
            background-color: #e73030;
            background-image: linear-gradient(to top, #ec1010, #e73030);
            transform-origin: bottom center;
            opacity: 0.9;
            box-shadow: inset 0 0 2vmin rgba(255, 255, 255, 0.5);
        }

        .flower__leaf--1 {
            transform: translate(-10%, 1%) rotateY(40deg) rotateX(-50deg);
        }

        .flower__leaf--2 {
            transform: translate(-50%, -4%) rotateX(40deg);
        }

        .flower__leaf--3 {
            transform: translate(-90%, 0%) rotateY(45deg) rotateX(50deg);
        }

        .flower__leaf--4 {
            width: 8vmin;
            height: 8vmin;
            transform-origin: bottom left;
            border-radius: 4vmin 10vmin 4vmin 4vmin;
            transform: translate(0%, 18%) rotateX(70deg) rotate(-43deg);
            background-image: linear-gradient(to top, #ec1010, #e73030);
            z-index: 1;
            opacity: 0.8;
        }

        .flower__white-circle {
            position: absolute;
            left: -3.5vmin;
            top: -3vmin;
            width: 9vmin;
            height: 4vmin;
            border-radius: 50%;
            background-color: #fff;
        }

        .flower__grass--bottom {
            margin-top: -2px;
            width: var(--line-w);
            height: 25vmin;
            background-image: linear-gradient(to top, transparent, var(--c));
        }

        .flower__grass__leaf {
            --size: 10vmin;
            position: absolute;
            width: calc(var(--size) * 2.1);
            height: var(--size);
            border-top-left-radius: var(--size);
            border-top-right-radius: var(--size);
            background-image: linear-gradient(
                to top,
                transparent,
                transparent 30%,
                var(--c)
            );
            z-index: 100;
        }

        .flower__grass__leaf--1 {
            top: -6%;
            left: 30%;
            --size: 6vmin;
            transform: rotate(-20deg);
            -webkit-animation: growing-grass-ans--1 2s 2.6s backwards;
            animation: growing-grass-ans--1 2s 2.6s backwards;
        }

        @-webkit-keyframes growing-grass-ans--1 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-20deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--1 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-20deg) scale(0);
            }
        }

        .flower__grass__leaf--2 {
            top: -5%;
            left: -110%;
            --size: 6vmin;
            transform: rotate(10deg);
            -webkit-animation: growing-grass-ans--2 2s 2.4s linear backwards;
            animation: growing-grass-ans--2 2s 2.4s linear backwards;
        }

        @-webkit-keyframes growing-grass-ans--2 {
            0% {
                transform-origin: bottom right;
                transform: rotate(10deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--2 {
            0% {
                transform-origin: bottom right;
                transform: rotate(10deg) scale(0);
            }
        }

        .flower__grass__leaf--3 {
            top: 5%;
            left: 60%;
            --size: 8vmin;
            transform: rotate(-18deg) rotateX(-20deg);
            -webkit-animation: growing-grass-ans--3 2s 2.2s linear backwards;
            animation: growing-grass-ans--3 2s 2.2s linear backwards;
        }

        @-webkit-keyframes growing-grass-ans--3 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-18deg) rotateX(-20deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--3 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-18deg) rotateX(-20deg) scale(0);
            }
        }

        .flower__grass__leaf--4 {
            top: 6%;
            left: -135%;
            --size: 8vmin;
            transform: rotate(2deg);
            -webkit-animation: growing-grass-ans--4 2s 2s linear backwards;
            animation: growing-grass-ans--4 2s 2s linear backwards;
        }

        @-webkit-keyframes growing-grass-ans--4 {
            0% {
                transform-origin: bottom right;
                transform: rotate(2deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--4 {
            0% {
                transform-origin: bottom right;
                transform: rotate(2deg) scale(0);
            }
        }

        .flower__grass__leaf--5 {
            top: 20%;
            left: 60%;
            --size: 10vmin;
            transform: rotate(-24deg) rotateX(-20deg);
            -webkit-animation: growing-grass-ans--5 2s 1.8s linear backwards;
            animation: growing-grass-ans--5 2s 1.8s linear backwards;
        }

        @-webkit-keyframes growing-grass-ans--5 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-24deg) rotateX(-20deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--5 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-24deg) rotateX(-20deg) scale(0);
            }
        }

        .flower__grass__leaf--6 {
            top: 22%;
            left: -180%;
            --size: 10vmin;
            transform: rotate(10deg);
            -webkit-animation: growing-grass-ans--6 2s 1.6s linear backwards;
            animation: growing-grass-ans--6 2s 1.6s linear backwards;
        }

        @-webkit-keyframes growing-grass-ans--6 {
            0% {
                transform-origin: bottom right;
                transform: rotate(10deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--6 {
            0% {
                transform-origin: bottom right;
                transform: rotate(10deg) scale(0);
            }
        }

        .flower__grass__leaf--7 {
            top: 39%;
            left: 70%;
            --size: 10vmin;
            transform: rotate(-10deg);
            -webkit-animation: growing-grass-ans--7 2s 1.4s linear backwards;
            animation: growing-grass-ans--7 2s 1.4s linear backwards;
        }

        @-webkit-keyframes growing-grass-ans--7 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-10deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--7 {
            0% {
                transform-origin: bottom left;
                transform: rotate(-10deg) scale(0);
            }
        }

        .flower__grass__leaf--8 {
            top: 40%;
            left: -215%;
            --size: 11vmin;
            transform: rotate(10deg);
            -webkit-animation: growing-grass-ans--8 2s 1.2s linear backwards;
            animation: growing-grass-ans--8 2s 1.2s linear backwards;
        }

        @-webkit-keyframes growing-grass-ans--8 {
            0% {
                transform-origin: bottom right;
                transform: rotate(10deg) scale(0);
            }
        }

        @keyframes growing-grass-ans--8 {
            0% {
                transform-origin: bottom right;
                transform: rotate(10deg) scale(0);
            }
        }

        .flower__grass__overlay {
            position: absolute;
            top: -10%;
            right: 0%;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.6);
            filter: blur(1.5vmin);
            z-index: 100;
        }

        .flower__g-long {
            --w: 2vmin;
            --h: 6vmin;
            --c: #147a33;
            position: absolute;
            bottom: 10vmin;
            left: -3vmin;
            transform-origin: bottom center;
            transform: rotate(-30deg) rotateY(-20deg);
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            -webkit-animation: flower-g-long-ans 3s linear infinite;
            animation: flower-g-long-ans 3s linear infinite;
        }

        @-webkit-keyframes flower-g-long-ans {
            0%,
            100% {
                transform: rotate(-30deg) rotateY(-20deg);
            }
            50% {
                transform: rotate(-32deg) rotateY(-20deg);
            }
        }

        @keyframes flower-g-long-ans {
            0%,
            100% {
                transform: rotate(-30deg) rotateY(-20deg);
            }
            50% {
                transform: rotate(-32deg) rotateY(-20deg);
            }
        }

        .flower__g-long__top {
            top: calc(var(--h) * -1);
            width: calc(var(--w) + 1vmin);
            height: var(--h);
            border-top-right-radius: 100%;
            border-right: 0.7vmin solid var(--c);
            transform: translate(-0.7vmin, 1vmin);
        }

        .flower__g-long__bottom {
            width: var(--w);
            height: 35vmin;
            transform-origin: bottom center;
            background-image: linear-gradient(to top, transparent 30%, var(--c));
            box-shadow: inset 0 0 2px rgba(0, 0, 0, 0.5);
            -webkit-clip-path: polygon(35% 0, 65% 1%, 100% 100%, 0% 100%);
            clip-path: polygon(35% 0, 65% 1%, 100% 100%, 0% 100%);
        }

        .flower__g-right {
            position: absolute;
            bottom: 6vmin;
            left: -2vmin;
            transform-origin: bottom left;
            transform: rotate(20deg);
        }

        .flower__g-right .leaf {
            width: 30vmin;
            height: 40vmin;
            border-top-left-radius: 100%;
            border-left: 2vmin solid #147a33;
            background-image: linear-gradient(
                to bottom,
                transparent,
                var(--dark-color) 60%
            );
            -webkit-mask-image: linear-gradient(to top, transparent 30%, #147a33 60%);
        }

        .flower__g-right--1 {
            -webkit-animation: flower-g-right-ans 2.5s linear infinite;
            animation: flower-g-right-ans 2.5s linear infinite;
        }

        .flower__g-right--2 {
            left: 5vmin;
            transform: rotateY(-180deg);
            -webkit-animation: flower-g-right-ans--2 3s linear infinite;
            animation: flower-g-right-ans--2 3s linear infinite;
        }

        .flower__g-right--2 .leaf {
            height: 75vmin;
            filter: blur(0.3vmin);
            opacity: 0.8;
        }

        @-webkit-keyframes flower-g-right-ans {
            0%,
            100% {
                transform: rotate(20deg);
            }
            50% {
                transform: rotate(24deg) rotateX(-20deg);
            }
        }

        @keyframes flower-g-right-ans {
            0%,
            100% {
                transform: rotate(20deg);
            }
            50% {
                transform: rotate(24deg) rotateX(-20deg);
            }
        }

        @-webkit-keyframes flower-g-right-ans--2 {
            0%,
            100% {
                transform: rotateY(-180deg) rotate(0deg) rotateX(-20deg);
            }
            50% {
                transform: rotateY(-180deg) rotate(6deg) rotateX(-20deg);
            }
        }

        @keyframes flower-g-right-ans--2 {
            0%,
            100% {
                transform: rotateY(-180deg) rotate(0deg) rotateX(-20deg);
            }
            50% {
                transform: rotateY(-180deg) rotate(6deg) rotateX(-20deg);
            }
        }

        .flower__g-front {
            position: absolute;
            bottom: 6vmin;
            left: 2.5vmin;
            z-index: 100;
            transform-origin: bottom center;
            transform: rotate(-28deg) rotateY(30deg) scale(1.04);
            -webkit-animation: flower__g-front-ans 2s linear infinite;
            animation: flower__g-front-ans 2s linear infinite;
        }

        @-webkit-keyframes flower__g-front-ans {
            0%,
            100% {
                transform: rotate(-28deg) rotateY(30deg) scale(1.04);
            }
            50% {
                transform: rotate(-35deg) rotateY(40deg) scale(1.04);
            }
        }

        @keyframes flower__g-front-ans {
            0%,
            100% {
                transform: rotate(-28deg) rotateY(30deg) scale(1.04);
            }
            50% {
                transform: rotate(-35deg) rotateY(40deg) scale(1.04);
            }
        }

        .flower__g-front__line {
            width: 0.3vmin;
            height: 20vmin;
            background-image: linear-gradient(
                to top,
                transparent,
                #079097,
                transparent 100%
            );
            position: relative;
        }

        .flower__g-front__leaf-wrapper {
            position: absolute;
            top: 0;
            left: 0;
            transform-origin: bottom left;
            transform: rotate(10deg);
        }

        .flower__g-front__leaf-wrapper:nth-child(even) {
            left: 0vmin;
            transform: rotateY(-180deg) rotate(5deg);
            -webkit-animation: flower__g-front__leaf-left-ans 1s ease-in backwards;
            animation: flower__g-front__leaf-left-ans 1s ease-in backwards;
        }

        .flower__g-front__leaf-wrapper:nth-child(odd) {
            -webkit-animation: flower__g-front__leaf-ans 1s ease-in backwards;
            animation: flower__g-front__leaf-ans 1s ease-in backwards;
        }

        .flower__g-front__leaf-wrapper--1 {
            top: -8vmin;
            transform: scale(0.7);
            -webkit-animation: flower__g-front__leaf-ans 1s 5.5s ease-in backwards !important;
            animation: flower__g-front__leaf-ans 1s 5.5s ease-in backwards !important;
        }

        .flower__g-front__leaf-wrapper--2 {
            top: -8vmin;
            transform: rotateY(-180deg) scale(0.7) !important;
            -webkit-animation: flower__g-front__leaf-left-ans-2 1s 4.6s ease-in backwards !important;
            animation: flower__g-front__leaf-left-ans-2 1s 4.6s ease-in backwards !important;
        }

        .flower__g-front__leaf-wrapper--3 {
            top: -3vmin;
            -webkit-animation: flower__g-front__leaf-ans 1s 4.6s ease-in backwards;
            animation: flower__g-front__leaf-ans 1s 4.6s ease-in backwards;
        }

        .flower__g-front__leaf-wrapper--4 {
            top: -3vmin;
            transform: rotateY(-180deg) scale(0.9) !important;
            -webkit-animation: flower__g-front__leaf-left-ans-2 1s 4.6s ease-in backwards !important;
            animation: flower__g-front__leaf-left-ans-2 1s 4.6s ease-in backwards !important;
        }

        @-webkit-keyframes flower__g-front__leaf-left-ans-2 {
            0% {
                transform: rotateY(-180deg) scale(0);
            }
        }

        @keyframes flower__g-front__leaf-left-ans-2 {
            0% {
                transform: rotateY(-180deg) scale(0);
            }
        }

        .flower__g-front__leaf-wrapper--5,
        .flower__g-front__leaf-wrapper--6 {
            top: 2vmin;
        }

        .flower__g-front__leaf-wrapper--7,
        .flower__g-front__leaf-wrapper--8 {
            top: 6.5vmin;
        }

        .flower__g-front__leaf-wrapper--2 {
            -webkit-animation-delay: 5.2s !important;
            animation-delay: 5.2s !important;
        }

        .flower__g-front__leaf-wrapper--3 {
            -webkit-animation-delay: 4.9s !important;
            animation-delay: 4.9s !important;
        }

        .flower__g-front__leaf-wrapper--5 {
            -webkit-animation-delay: 4.3s !important;
            animation-delay: 4.3s !important;
        }

        .flower__g-front__leaf-wrapper--6 {
            -webkit-animation-delay: 4.1s !important;
            animation-delay: 4.1s !important;
        }

        .flower__g-front__leaf-wrapper--7 {
            -webkit-animation-delay: 3.8s !important;
            animation-delay: 3.8s !important;
        }

        .flower__g-front__leaf-wrapper--8 {
            -webkit-animation-delay: 3.5s !important;
            animation-delay: 3.5s !important;
        }

        @-webkit-keyframes flower__g-front__leaf-ans {
            0% {
                transform: rotate(10deg) scale(0);
            }
        }

        @keyframes flower__g-front__leaf-ans {
            0% {
                transform: rotate(10deg) scale(0);
            }
        }

        @-webkit-keyframes flower__g-front__leaf-left-ans {
            0% {
                transform: rotateY(-180deg) rotate(5deg) scale(0);
            }
        }

        @keyframes flower__g-front__leaf-left-ans {
            0% {
                transform: rotateY(-180deg) rotate(5deg) scale(0);
            }
        }

        .flower__g-front__leaf {
            width: 10vmin;
            height: 10vmin;
            border-radius: 100% 0% 0% 100%/100% 100% 0% 0%;
            box-shadow: inset 0 2px 1vmin hsla(184deg, 97%, 58%, 0.2);
            background-image: linear-gradient(
                to bottom left,
                transparent,
                var(--dark-color)
            ),
            linear-gradient(to bottom right, #159faa 50%, transparent 50%, transparent);
            -webkit-mask-image: linear-gradient(
                to bottom right,
                #159faa 50%,
                transparent 50%,
                transparent
            );
            mask-image: linear-gradient(
                to bottom right,
                #159faa 50%,
                transparent 50%,
                transparent
            );
        }

        .flower__g-fr {
            position: absolute;
            bottom: -4vmin;
            left: vmin;
            transform-origin: bottom left;
            z-index: 10;
            -webkit-animation: flower__g-fr-ans 2s linear infinite;
            animation: flower__g-fr-ans 2s linear infinite;
        }

        @-webkit-keyframes flower__g-fr-ans {
            0%,
            100% {
                transform: rotate(2deg);
            }
            50% {
                transform: rotate(4deg);
            }
        }

        @keyframes flower__g-fr-ans {
            0%,
            100% {
                transform: rotate(2deg);
            }
            50% {
                transform: rotate(4deg);
            }
        }

        .flower__g-fr .leaf {
            width: 30vmin;
            height: 40vmin;
            border-top-left-radius: 100%;
            border-left: 2vmin solid #079097;
            -webkit-mask-image: linear-gradient(to top, transparent 25%, #079097 50%);
            position: relative;
            z-index: 1;
        }

        .flower__g-fr__leaf {
            position: absolute;
            top: 0;
            left: 0;
            width: 10vmin;
            height: 10vmin;
            border-radius: 100% 0% 0% 100%/100% 100% 0% 0%;
            box-shadow: inset 0 2px 1vmin hsla(184deg, 97%, 58%, 0.2);
            background-image: linear-gradient(
                to bottom left,
                transparent,
                var(--dark-color) 98%
            ),
            linear-gradient(to bottom right, #23f0ff 45%, transparent 50%, transparent);
            -webkit-mask-image: linear-gradient(
                135deg,
                #159faa 40%,
                transparent 50%,
                transparent
            );
        }

        .flower__g-fr__leaf--1 {
            left: 20vmin;
            transform: rotate(45deg);
            -webkit-animation: flower__g-fr-leaft-ans-1 0.5s 5.2s linear backwards;
            animation: flower__g-fr-leaft-ans-1 0.5s 5.2s linear backwards;
        }

        @-webkit-keyframes flower__g-fr-leaft-ans-1 {
            0% {
                transform-origin: left;
                transform: rotate(45deg) scale(0);
            }
        }

        @keyframes flower__g-fr-leaft-ans-1 {
            0% {
                transform-origin: left;
                transform: rotate(45deg) scale(0);
            }
        }

        .flower__g-fr__leaf--2 {
            left: 12vmin;
            top: -7vmin;
            transform: rotate(25deg) rotateY(-180deg);
            -webkit-animation: flower__g-fr-leaft-ans-6 0.5s 5s linear backwards;
            animation: flower__g-fr-leaft-ans-6 0.5s 5s linear backwards;
        }

        .flower__g-fr__leaf--3 {
            left: 15vmin;
            top: 6vmin;
            transform: rotate(55deg);
            -webkit-animation: flower__g-fr-leaft-ans-5 0.5s 4.8s linear backwards;
            animation: flower__g-fr-leaft-ans-5 0.5s 4.8s linear backwards;
        }

        .flower__g-fr__leaf--4 {
            left: 6vmin;
            top: -2vmin;
            transform: rotate(25deg) rotateY(-180deg);
            -webkit-animation: flower__g-fr-leaft-ans-6 0.5s 4.6s linear backwards;
            animation: flower__g-fr-leaft-ans-6 0.5s 4.6s linear backwards;
        }

        .flower__g-fr__leaf--5 {
            left: 10vmin;
            top: 14vmin;
            transform: rotate(55deg);
            -webkit-animation: flower__g-fr-leaft-ans-5 0.5s 4.4s linear backwards;
            animation: flower__g-fr-leaft-ans-5 0.5s 4.4s linear backwards;
        }

        @-webkit-keyframes flower__g-fr-leaft-ans-5 {
            0% {
                transform-origin: left;
                transform: rotate(55deg) scale(0);
            }
        }

        @keyframes flower__g-fr-leaft-ans-5 {
            0% {
                transform-origin: left;
                transform: rotate(55deg) scale(0);
            }
        }

        .flower__g-fr__leaf--6 {
            left: 0vmin;
            top: 6vmin;
            transform: rotate(25deg) rotateY(-180deg);
            -webkit-animation: flower__g-fr-leaft-ans-6 0.5s 4.2s linear backwards;
            animation: flower__g-fr-leaft-ans-6 0.5s 4.2s linear backwards;
        }

        @-webkit-keyframes flower__g-fr-leaft-ans-6 {
            0% {
                transform-origin: right;
                transform: rotate(25deg) rotateY(-180deg) scale(0);
            }
        }

        @keyframes flower__g-fr-leaft-ans-6 {
            0% {
                transform-origin: right;
                transform: rotate(25deg) rotateY(-180deg) scale(0);
            }
        }

        .flower__g-fr__leaf--7 {
            left: 5vmin;
            top: 22vmin;
            transform: rotate(45deg);
            -webkit-animation: flower__g-fr-leaft-ans-7 0.5s 4s linear backwards;
            animation: flower__g-fr-leaft-ans-7 0.5s 4s linear backwards;
        }

        @-webkit-keyframes flower__g-fr-leaft-ans-7 {
            0% {
                transform-origin: left;
                transform: rotate(45deg) scale(0);
            }
        }

        @keyframes flower__g-fr-leaft-ans-7 {
            0% {
                transform-origin: left;
                transform: rotate(45deg) scale(0);
            }
        }

        .flower__g-fr__leaf--8 {
            left: -4vmin;
            top: 15vmin;
            transform: rotate(15deg) rotateY(-180deg);
            -webkit-animation: flower__g-fr-leaft-ans-8 0.5s 3.8s linear backwards;
            animation: flower__g-fr-leaft-ans-8 0.5s 3.8s linear backwards;
        }

        @-webkit-keyframes flower__g-fr-leaft-ans-8 {
            0% {
                transform-origin: right;
                transform: rotate(15deg) rotateY(-180deg) scale(0);
            }
        }

        @keyframes flower__g-fr-leaft-ans-8 {
            0% {
                transform-origin: right;
                transform: rotate(15deg) rotateY(-180deg) scale(0);
            }
        }

        .long-g {
            position: absolute;
            bottom: 25vmin;
            left: -42vmin;
            transform-origin: bottom left;
        }

        .long-g--1 {
            bottom: 0vmin;
            transform: scale(0.8) rotate(-5deg);
        }

        .long-g--1 .leaf {
            -webkit-mask-image: linear-gradient(
                to top,
                transparent 40%,
                #079097 80%
            ) !important;
        }

        .long-g--1 .leaf--1 {
            --w: 5vmin;
            --h: 30vmin;
            left: -2vmin;
            transform: rotate(3deg) rotateY(-180deg);
        }

        .long-g--2,
        .long-g--3 {
            bottom: -3vmin;
            left: -35vmin;
            transform-origin: center;
            transform: scale(0.6) rotateX(60deg);
        }

        .long-g--2 .leaf,
        .long-g--3 .leaf {
            -webkit-mask-image: linear-gradient(
                to top,
                transparent 50%,
                #079097 80%
            ) !important;
        }

        .long-g--2 .leaf--1,
        .long-g--3 .leaf--1 {
            left: -1vmin;
            transform: rotateY(-180deg);
        }

        .long-g--3 {
            left: -17vmin;
            bottom: 0vmin;
        }

        .long-g--3 .leaf {
            -webkit-mask-image: linear-gradient(
                to top,
                transparent 40%,
                #079097 80%
            ) !important;
        }

        .long-g--4 {
            left: 25vmin;
            bottom: -3vmin;
            transform-origin: center;
            transform: scale(0.6) rotateX(60deg);
        }

        .long-g--4 .leaf {
            -webkit-mask-image: linear-gradient(
                to top,
                transparent 50%,
                #079097 80%
            ) !important;
        }

        .long-g--5 {
            left: 42vmin;
            bottom: 0vmin;
            transform: scale(0.8) rotate(2deg);
        }

        .long-g--6 {
            left: 0vmin;
            bottom: -20vmin;
            z-index: 100;
            filter: blur(0.3vmin);
            transform: scale(0.8) rotate(2deg);
        }

        .long-g--7 {
            left: 35vmin;
            bottom: 20vmin;
            z-index: -1;
            filter: blur(0.3vmin);
            transform: scale(0.6) rotate(2deg);
            opacity: 0.7;
        }

        .long-g .leaf {
            --w: 15vmin;
            --h: 20vmin;
            --c: #079097;
            position: absolute;
            bottom: 0;
            width: var(--w);
            height: var(--h);
            border-top-left-radius: 100%;
            border-left: 2vmin solid var(--c);
            -webkit-mask-image: linear-gradient(
                to top,
                transparent 20%,
                var(--dark-color)
            );
            transform-origin: bottom center;
        }

        .long-g .leaf--0 {
            left: 2vmin;
            -webkit-animation: leaf-ans-1 4s linear infinite;
            animation: leaf-ans-1 4s linear infinite;
        }

        .long-g .leaf--1 {
            --w: 5vmin;
            --h: 20vmin;
            -webkit-animation: leaf-ans-1 4s linear infinite;
            animation: leaf-ans-1 4s linear infinite;
        }

        .long-g .leaf--2 {
            --w: 10vmin;
            --h: 20vmin;
            left: -0.5vmin;
            bottom: 5vmin;
            transform-origin: bottom left;
            transform: rotateY(-180deg);
            -webkit-animation: leaf-ans-2 3s linear infinite;
            animation: leaf-ans-2 3s linear infinite;
        }

        .long-g .leaf--3 {
            --w: 5vmin;
            --h: 10vmin;
            left: -1vmin;
            bottom: 3.2vmin;
            transform-origin: bottom left;
            transform: rotate(-10deg) rotateY(-180deg);
            -webkit-animation: leaf-ans-3 3s linear infinite;
            animation: leaf-ans-3 3s linear infinite;
        }

        @-webkit-keyframes leaf-ans-1 {
            0%,
            100% {
                transform: rotate(-5deg) scale(1);
            }
            50% {
                transform: rotate(5deg) scale(1.1);
            }
        }

        @keyframes leaf-ans-1 {
            0%,
            100% {
                transform: rotate(-5deg) scale(1);
            }
            50% {
                transform: rotate(5deg) scale(1.1);
            }
        }

        @-webkit-keyframes leaf-ans-2 {
            0%,
            100% {
                transform: rotateY(-180deg) rotate(5deg);
            }
            50% {
                transform: rotateY(-180deg) rotate(0deg) scale(1.1);
            }
        }

        @keyframes leaf-ans-2 {
            0%,
            100% {
                transform: rotateY(-180deg) rotate(5deg);
            }
            50% {
                transform: rotateY(-180deg) rotate(0deg) scale(1.1);
            }
        }

        @-webkit-keyframes leaf-ans-3 {
            0%,
            100% {
                transform: rotate(-10deg) rotateY(-180deg);
            }
            50% {
                transform: rotate(-20deg) rotateY(-180deg);
            }
        }

        @keyframes leaf-ans-3 {
            0%,
            100% {
                transform: rotate(-10deg) rotateY(-180deg);
            }
            50% {
                transform: rotate(-20deg) rotateY(-180deg);
            }
        }

        .grow-ans {
            -webkit-animation: grow-ans 2s var(--d) backwards;
            animation: grow-ans 2s var(--d) backwards;
        }

        @-webkit-keyframes grow-ans {
            0% {
                transform: scale(0);
                opacity: 0;
            }
        }

        @keyframes grow-ans {
            0% {
                transform: scale(0);
                opacity: 0;
            }
        }

        @-webkit-keyframes light-ans {
            0% {
                opacity: 0;
                transform: translateY(0vmin);
            }
            25% {
                opacity: 1;
                transform: translateY(-5vmin) translateX(-2vmin);
            }
            50% {
                opacity: 1;
                transform: translateY(-15vmin) translateX(2vmin);
                filter: blur(0.2vmin);
            }
            75% {
                transform: translateY(-20vmin) translateX(-2vmin);
                filter: blur(0.2vmin);
            }
            100% {
                transform: translateY(-30vmin);
                opacity: 0;
                filter: blur(1vmin);
            }
        }

        @keyframes light-ans {
            0% {
                opacity: 0;
                transform: translateY(0vmin);
            }
            25% {
                opacity: 1;
                transform: translateY(-5vmin) translateX(-2vmin);
            }
            50% {
                opacity: 1;
                transform: translateY(-15vmin) translateX(2vmin);
                filter: blur(0.2vmin);
            }
            75% {
                transform: translateY(-20vmin) translateX(-2vmin);
                filter: blur(0.2vmin);
            }
            100% {
                transform: translateY(-30vmin);
                opacity: 0;
                filter: blur(1vmin);
            }
        }

        @-webkit-keyframes moving-flower-1 {
            0%,
            100% {
                transform: rotate(2deg);
            }
            50% {
                transform: rotate(-2deg);
            }
        }

        @keyframes moving-flower-1 {
            0%,
            100% {
                transform: rotate(2deg);
            }
            50% {
                transform: rotate(-2deg);
            }
        }

        @-webkit-keyframes moving-flower-2 {
            0%,
            100% {
                transform: rotate(18deg);
            }
            50% {
                transform: rotate(14deg);
            }
        }

        @keyframes moving-flower-2 {
            0%,
            100% {
                transform: rotate(18deg);
            }
            50% {
                transform: rotate(14deg);
            }
        }

        @-webkit-keyframes moving-flower-3 {
            0%,
            100% {
                transform: rotate(-18deg);
            }
            50% {
                transform: rotate(-20deg) rotateY(-10deg);
            }
        }

        @keyframes moving-flower-3 {
            0%,
            100% {
                transform: rotate(-18deg);
            }
            50% {
                transform: rotate(-20deg) rotateY(-10deg);
            }
        }

        @-webkit-keyframes blooming-leaf-right {
            0% {
                transform-origin: left;
                transform: rotate(70deg) rotateY(30deg) scale(0);
            }
        }

        @keyframes blooming-leaf-right {
            0% {
                transform-origin: left;
                transform: rotate(70deg) rotateY(30deg) scale(0);
            }
        }

        @-webkit-keyframes blooming-leaf-left {
            0% {
                transform-origin: right;
                transform: rotate(-70deg) rotateY(30deg) scale(0);
            }
        }

        @keyframes blooming-leaf-left {
            0% {
                transform-origin: right;
                transform: rotate(-70deg) rotateY(30deg) scale(0);
            }
        }

        @-webkit-keyframes grow-flower-tree {
            0% {
                height: 0;
                border-radius: 1vmin;
            }
        }

        @keyframes grow-flower-tree {
            0% {
                height: 0;
                border-radius: 1vmin;
            }
        }

        @-webkit-keyframes blooming-flower {
            0% {
                transform: scale(0);
            }
        }

        @keyframes blooming-flower {
            0% {
                transform: scale(0);
            }
        }

        @-webkit-keyframes moving-grass {
            0%,
            100% {
                transform: rotate(-48deg) rotateY(40deg);
            }
            50% {
                transform: rotate(-50deg) rotateY(40deg);
            }
        }

        @keyframes moving-grass {
            0%,
            100% {
                transform: rotate(-48deg) rotateY(40deg);
            }
            50% {
                transform: rotate(-50deg) rotateY(40deg);
            }
        }

        @-webkit-keyframes moving-grass--2 {
            0%,
            100% {
                transform: scale(0.5) rotate(75deg) rotateX(10deg) rotateY(-200deg);
            }
            50% {
                transform: scale(0.5) rotate(79deg) rotateX(10deg) rotateY(-200deg);
            }
        }

        @keyframes moving-grass--2 {
            0%,
            100% {
                transform: scale(0.5) rotate(75deg) rotateX(10deg) rotateY(-200deg);
            }
            50% {
                transform: scale(0.5) rotate(79deg) rotateX(10deg) rotateY(-200deg);
            }
        }

        .growing-grass {
            -webkit-animation: growing-grass-ans 1s 2s backwards;
            animation: growing-grass-ans 1s 2s backwards;
        }

        @-webkit-keyframes growing-grass-ans {
            0% {
                transform: scale(0);
            }
        }

        @keyframes growing-grass-ans {
            0% {
                transform: scale(0);
            }
        }

        .container * {
            -webkit-animation-play-state: paused !important;
            animation-play-state: paused !important;
        }

        /* Letter Template Styles */
        .letter-body {
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #ffeef8 0%, #f0f8ff 100%);
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            overflow-y: auto;
        }

        .letter-container {
            max-width: 600px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            overflow: hidden;
            position: relative;
        }

        .letter-header {
            background: linear-gradient(45deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .letter-cute-border {
            position: absolute;
            top: 10px;
            left: 10px;
            right: 10px;
            bottom: 10px;
            border: 3px dashed rgba(255,255,255,0.6);
            border-radius: 15px;
        }

        .letter-hearts {
            position: absolute;
            font-size: 20px;
            animation: float 3s ease-in-out infinite;
        }

        .letter-heart1 { top: 15px; left: 20px; animation-delay: 0s; }
        .letter-heart2 { top: 20px; right: 30px; animation-delay: 1s; }
        .letter-heart3 { bottom: 15px; left: 40px; animation-delay: 2s; }
        .letter-heart4 { bottom: 20px; right: 20px; animation-delay: 0.5s; }

        .letter-title {
            font-size: 28px;
            color: #d63384;
            margin: 0;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            position: relative;
            z-index: 2;
        }

        .letter-content {
            padding: 40px;
            line-height: 1.8;
            color: #495057;
            position: relative;
        }

        .letter-decorative-elements {
            position: absolute;
            font-size: 24px;
            opacity: 0.3;
            pointer-events: none;
        }

        .letter-heart5 { top: 20px; right: 30px; }
        .letter-heart6 { bottom: 100px; left: 20px; }

        .letter-text {
            background: rgba(255, 182, 193, 0.1);
            padding: 25px;
            border-radius: 15px;
            border-left: 4px solid #ff69b4;
            margin: 20px 0;
            position: relative;
            white-space: pre-line;
        }

        .letter-signature-area {
            text-align: right;
            margin-top: 30px;
            font-style: italic;
            color: #6c757d;
        }

        .letter-cute-footer {
            background: linear-gradient(45deg, #a8edea 0%, #fed6e3 100%);
            padding: 20px;
            text-align: center;
            font-size: 14px;
            color: #495057;
        }

        .letter-envelope-decoration {
            display: inline-block;
            margin: 0 10px;
            font-size: 18px;
            animation: bounce 2s infinite;
        }

        .back-button {
            position: fixed;
            top: 20px;
            left: 20px;
            background: #d63384;
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(214, 51, 132, 0.3);
            transition: all 0.3s ease;
            z-index: 1000;
        }

        .back-button:hover {
            background: #b02a5b;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(214, 51, 132, 0.4);
        }

        @keyframes sparkleAnimation {
            0% {
                opacity: 1;
                transform: scale(0) rotate(0deg);
            }
            50% {
                opacity: 1;
                transform: scale(1) rotate(180deg);
            }
            100% {
                opacity: 0;
                transform: scale(0) rotate(360deg);
            }
        }

        @media (max-width: 768px) {
            .letter-container {
                margin: 10px;
                border-radius: 15px;
            }
            
            .letter-content {
                padding: 25px;
            }
            
            .letter-title {
                font-size: 24px;
            }
        }
    </style>
    <title>hi!</title>
</head>
<body class="container">
    <div class="night"></div>
    <div class="text">
        <div class="wrapper">
            <div class="lid one"></div>
            <div class="lid two"></div>
            <div class="envelope"></div>
            <div class="letter">
                <p style="font-size:medium"> I hope this letter finds you, even if I'm too late</p>
            </div>
        </div>
        <div class="buttons">
            <button id="openBtn">Open</button>
            <button id="closeBtn" style="display: none;">Read</button>
        </div>
    </div>
    
    <div class="flowers">
      <div class="flower flower--1">
        <div class="flower__leafs flower__leafs--1">
          <div class="flower__leaf flower__leaf--1"></div>
          <div class="flower__leaf flower__leaf--2"></div>
          <div class="flower__leaf flower__leaf--3"></div>
          <div class="flower__leaf flower__leaf--4"></div>
          <div class="flower__white-circle"></div>
  
          <div class="flower__light flower__light--1"></div>
          <div class="flower__light flower__light--2"></div>
          <div class="flower__light flower__light--3"></div>
          <div class="flower__light flower__light--4"></div>
          <div class="flower__light flower__light--5"></div>
          <div class="flower__light flower__light--6"></div>
          <div class="flower__light flower__light--7"></div>
          <div class="flower__light flower__light--8"></div>
  
        </div>
        <div class="flower__line">
          <div class="flower__line__leaf flower__line__leaf--1"></div>
          <div class="flower__line__leaf flower__line__leaf--2"></div>
          <div class="flower__line__leaf flower__line__leaf--3"></div>
          <div class="flower__line__leaf flower__line__leaf--4"></div>
          <div class="flower__line__leaf flower__line__leaf--5"></div>
          <div class="flower__line__leaf flower__line__leaf--6"></div>
        </div>
      </div>
  
      <div class="flower flower--2">
        <div class="flower__leafs flower__leafs--2">
          <div class="flower__leaf flower__leaf--1"></div>
          <div class="flower__leaf flower__leaf--2"></div>
          <div class="flower__leaf flower__leaf--3"></div>
          <div class="flower__leaf flower__leaf--4"></div>
          <div class="flower__white-circle"></div>
  
          <div class="flower__light flower__light--1"></div>
          <div class="flower__light flower__light--2"></div>
          <div class="flower__light flower__light--3"></div>
          <div class="flower__light flower__light--4"></div>
          <div class="flower__light flower__light--5"></div>
          <div class="flower__light flower__light--6"></div>
          <div class="flower__light flower__light--7"></div>
          <div class="flower__light flower__light--8"></div>
  
        </div>
        <div class="flower__line">
          <div class="flower__line__leaf flower__line__leaf--1"></div>
          <div class="flower__line__leaf flower__line__leaf--2"></div>
          <div class="flower__line__leaf flower__line__leaf--3"></div>
          <div class="flower__line__leaf flower__line__leaf--4"></div>
        </div>
      </div>
  
      <div class="flower flower--3">
        <div class="flower__leafs flower__leafs--3">
          <div class="flower__leaf flower__leaf--1"></div>
          <div class="flower__leaf flower__leaf--2"></div>
          <div class="flower__leaf flower__leaf--3"></div>
          <div class="flower__leaf flower__leaf--4"></div>
          <div class="flower__white-circle"></div>
  
          <div class="flower__light flower__light--1"></div>
          <div class="flower__light flower__light--2"></div>
          <div class="flower__light flower__light--3"></div>
          <div class="flower__light flower__light--4"></div>
          <div class="flower__light flower__light--5"></div>
          <div class="flower__light flower__light--6"></div>
          <div class="flower__light flower__light--7"></div>
          <div class="flower__light flower__light--8"></div>
  
        </div>
        <div class="flower__line">
          <div class="flower__line__leaf flower__line__leaf--1"></div>
          <div class="flower__line__leaf flower__line__leaf--2"></div>
          <div class="flower__line__leaf flower__line__leaf--3"></div>
          <div class="flower__line__leaf flower__line__leaf--4"></div>
        </div>
      </div>
  
      <div class="grow-ans" style="--d:1.2s">
        <div class="flower__g-long">
          <div class="flower__g-long__top"></div>
          <div class="flower__g-long__bottom"></div>
        </div>
      </div>
  
      <div class="growing-grass">
        <div class="flower__grass flower__grass--1">
          <div class="flower__grass--top"></div>
          <div class="flower__grass--bottom"></div>
          <div class="flower__grass__leaf flower__grass__leaf--1"></div>
          <div class="flower__grass__leaf flower__grass__leaf--2"></div>
          <div class="flower__grass__leaf flower__grass__leaf--3"></div>
          <div class="flower__grass__leaf flower__grass__leaf--4"></div>
          <div class="flower__grass__leaf flower__grass__leaf--5"></div>
          <div class="flower__grass__leaf flower__grass__leaf--6"></div>
          <div class="flower__grass__leaf flower__grass__leaf--7"></div>
          <div class="flower__grass__leaf flower__grass__leaf--8"></div>
          <div class="flower__grass__overlay"></div>
        </div>
      </div>

      <div class="growing-grass">
        <div class="flower__grass flower__grass--2">
          <div class="flower__grass--top"></div>
          <div class="flower__grass--bottom"></div>
          <div class="flower__grass__leaf flower__grass__leaf--1"></div>
          <div class="flower__grass__leaf flower__grass__leaf--2"></div>
          <div class="flower__grass__leaf flower__grass__leaf--3"></div>
          <div class="flower__grass__leaf flower__grass__leaf--4"></div>
          <div class="flower__grass__leaf flower__grass__leaf--5"></div>
          <div class="flower__grass__leaf flower__grass__leaf--6"></div>
          <div class="flower__grass__leaf flower__grass__leaf--7"></div>
          <div class="flower__grass__leaf flower__grass__leaf--8"></div>
          <div class="flower__grass__overlay"></div>
        </div>
      </div>
  
      <div class="grow-ans" style="--d:2.4s">
        <div class="flower__g-right flower__g-right--1">
          <div class="leaf"></div>
        </div>
      </div>
  
      <div class="grow-ans" style="--d:2.8s">
        <div class="flower__g-right flower__g-right--2">
          <div class="leaf"></div>
        </div>
      </div>
  
      <div class="grow-ans" style="--d:2.8s">
        <div class="flower__g-front">
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--1">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--2">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--3">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--4">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--5">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--6">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--7">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__leaf-wrapper flower__g-front__leaf-wrapper--8">
            <div class="flower__g-front__leaf"></div>
          </div>
          <div class="flower__g-front__line"></div>
        </div>
      </div>
  
      <div class="grow-ans" style="--d:3.2s">
        <div class="flower__g-fr">
          <div class="leaf"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--1"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--2"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--3"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--4"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--5"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--6"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--7"></div>
          <div class="flower__g-fr__leaf flower__g-fr__leaf--8"></div>
        </div>
      </div>
  
      <div class="long-g long-g--0">
        <div class="grow-ans" style="--d:3s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:2.2s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:3.4s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:3.6s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
  
      <div class="long-g long-g--1">
        <div class="grow-ans" style="--d:3.6s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:3.8s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:4s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:4.2s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
  
      <div class="long-g long-g--2">
        <div class="grow-ans" style="--d:4s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:4.2s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:4.4s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:4.6s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
  
      <div class="long-g long-g--3">
        <div class="grow-ans" style="--d:4s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:4.2s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:3s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:3.6s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
  
      <div class="long-g long-g--4">
        <div class="grow-ans" style="--d:4s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:4.2s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:3s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:3.6s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
  
      <div class="long-g long-g--5">
        <div class="grow-ans" style="--d:4s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:4.2s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:3s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:3.6s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
  
      <div class="long-g long-g--6">
        <div class="grow-ans" style="--d:4.2s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:4.4s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:4.6s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:4.8s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
  
      <div class="long-g long-g--7">
        <div class="grow-ans" style="--d:3s">
          <div class="leaf leaf--0"></div>
        </div>
        <div class="grow-ans" style="--d:3.2s">
          <div class="leaf leaf--1"></div>
        </div>
        <div class="grow-ans" style="--d:3.5s">
          <div class="leaf leaf--2"></div>
        </div>
        <div class="grow-ans" style="--d:3.6s">
          <div class="leaf leaf--3"></div>
        </div>
      </div>
    </div>

    <!-- Letter Reading Interface -->
    <div id="letterInterface" style="display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 1000; overflow-y: auto;">
        <div class="letter-body">
            <button class="back-button" id="backToEnvelope">← Back</button>
            
            <div class="letter-container">
                <div class="letter-header">
                    <div class="letter-cute-border"></div>
                    <div class="letter-hearts letter-heart1">♡</div>
                    <div class="letter-hearts letter-heart2">♡</div>
                    <div class="letter-hearts letter-heart3">♡</div>
                    <div class="letter-hearts letter-heart4">♡</div>

                </div>

                <div class="letter-content">
                    <div class="letter-decorative-elements letter-heart5">♡</div>
                    <div class="letter-decorative-elements letter-heart6">♡</div>

                    <div class="letter-text">This is a message for you, and only you, Jarren. A message to express my feelings, not to pressure and overwhelm you.

I want you to know that I prayed and still prayed for you, though we have different religions. I waited—I still am waiting for you. I can't let go of you even after all those rollercoaster ride, I still am actually in that ride. I thought you hate me, until nag-text ka sa akin this August.

I don't really know how you see me, and it leaves me wondering. My heart still yearns for you after all ng nalaman ko. I look forward to you in my future even though I don't know if you even see me in your present. I can't even look you in the eye because I'm nervous. I love the phrase "our eyes are the window to our soul," but with you, I can't tell what you're thinking. You're unpredictable, but I could never hate you.

I don't know a lot about you now, I don't know how much you've changed, but I've always wanted to know everything about you. I've always been ready to love everything about you. I might regret saying these things, but I don't regret liking you.

While I am confused with how you see me, my heart is so sure of loving you. Tiniis ko na makitang mahalin ka ng ibang tao when I so badly wanted to show everyone that I do too, harder and longer than they did. The only direct thing I ever did for you was to ask God to take care of you and protect you, like He always does. You're excelling in your studies, and in whatever you do, I'll be cheering for you. I hope luck follows you like how my eyes do. I'll always want the greatest things for you to happen.

I know I pushed you away before, because I was scared. It was just all so overwhelming, we have different religions, we're young, and a friend of mine liked you. With you, it was always different. I looked forward to your texts, almost as if I wanted to be the one to text first. Which I did, for you. I was willing to take risks. Thank you for even giving me the chance to be friends with you, Ren.

I liked you through all of it. I'm not rushing you, and I'm not rushing things. I just hope that when you read this, you'll know what you want. Because I want to love you without having to think about letting go for the sake of freeing you. Whether you like me or not, as I said, I'll always be cheering for you and admiring you quietly.

No matter your answer, I just wanted you to know how special you are. You filled my days with excitement and my heart with warmth, in ways I never expected. I want you to talk to me without limiting yourself. I can't help but notice na naiilang ka, I hope you can talk to me gaya ng how you talk to me dati. Doesn't mean I'm forcing you to talk to me ah hehe. I just hope you'll have the courage to say what you want sa akin, anything, kahit na bad words pa 'yan.

Just knowing you exist in the same space as me makes me happy. You don't even have to try, and you still become the best part of my day. If I ever get the chance to love you fully, I promise I'll do it gently, without fear, and with all the patience in the world. You stayed like a season, in my heart and mind, unforgettable, even if everything else changes.

I've written a lot of things for you, but I never sent them. And I still could write a lot of things for you.

It's hard not to be amazed by you, Jarren. You probably don't even realize it, but you're really attractive, incredibly good-looking. You look effortlessly good whether you're drumming, playing chess, or just walking by. Don't ever belittle yourself, pogi-pogi eh, you've got it all.

I don't want to make you confused. Just so you know, you've been my 'crush' for way longer than I'm proud to admit. Not a single thing could change how my heart beats for you. There's not a day that I don't think of you. There is nobody else I see other than you. At school or wherever, I always search for you. Gusto kita, ikaw lang ang gusto ko.

I haven't given you anything in return, and I've always dreamed of a confession face-to-face or giving a letter directly, kaso with you, I can only give you this ngayon. Sa ayaw at gusto mo, joke hehe.

Alam ko na you don't plan on having to do anything with me anymore, pero I just can't keep this from you. I know this might not change anything, but keeping all of this to myself felt heavier than telling you the truth. Sorry, for everything and for bothering you, pero I want to be a bother sa'yo, just this once. Thank you for also everything, hindi ko na maisa-isa pa. Thank you for reading my message this far. I apologize for it's a bit long than I intended, but it's actually shorter than what I wanted to say, 'cause words just won't be enough for you. I wish you love, luck, hope, everything, and nothing but the best.

Please don't feel pressured to respond the way I hope. I completely respect your decisions. Just knowing you read this is enough for me. 🤍</div>

                    <div class="letter-signature-area">
                        With love and warm wishes
                    </div>
                </div>

                <div class="letter-cute-footer">
                    <span class="letter-envelope-decoration">💌</span>
                </div>
            </div>
        </div>
    </div>

    <script src="script.js"></script>
    <script>onload = () => {
      
      document.body.classList.remove("container3")
    document.body.classList.remove("container");
  };

  const wrapper = document.querySelector(".wrapper");
  const openBtn = document.getElementById("openBtn");
  const closeBtn = document.getElementById("closeBtn");
  
  openBtn.addEventListener("click", () => {
      wrapper.classList.add("open");
      openBtn.style.display = "none";
      closeBtn.style.display = "inline-block";
  });
  
  closeBtn.addEventListener("click", () => {
      // Hide the envelope interface
      document.querySelector('.text').style.display = 'none';
      document.querySelector('.flowers').style.display = 'none';
      document.querySelector('.night').style.display = 'none';
      
      // Show the letter interface
      document.getElementById('letterInterface').style.display = 'block';
  });

  // Letter interface functionality
  document.getElementById('backToEnvelope').addEventListener('click', () => {
      // Show the envelope interface
      document.querySelector('.text').style.display = 'block';
      document.querySelector('.flowers').style.display = 'block';
      document.querySelector('.night').style.display = 'block';
      
      // Hide the letter interface
      document.getElementById('letterInterface').style.display = 'none';
      
      // Reset envelope state
      wrapper.classList.remove("open");
      wrapper.classList.remove("container3");
      openBtn.style.display = "inline-block";
      closeBtn.style.display = "none";
  });

  // Add sparkle effects for the letter interface
  document.addEventListener('click', function(e) {
      if (e.target.closest('.letter-container')) {
          createLetterSparkle(e.clientX, e.clientY);
      }
  });

  function createLetterSparkle(x, y) {
      const sparkle = document.createElement('div');
      sparkle.innerHTML = '✨';
      sparkle.style.position = 'fixed';
      sparkle.style.left = x + 'px';
      sparkle.style.top = y + 'px';
      sparkle.style.pointerEvents = 'none';
      sparkle.style.fontSize = '20px';
      sparkle.style.zIndex = '1000';
      sparkle.style.animation = 'sparkleAnimation 1s ease-out forwards';
      
      document.body.appendChild(sparkle);
      
      setTimeout(() => {
          sparkle.remove();
      }, 1000);
  }
  
  </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9853ba51e3bbfecb',t:'MTc1ODg5OTg0My4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
