<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alwy Mudzaky - IT Support & Tek</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #0D47A1;      /* Biru lebih gelap untuk kontras lebih baik */
            --secondary-color: #1976D2;    /* Biru sedang lebih terang */
            --accent-color: #00BCD4;       /* Cyan lebih terang */
            --light-color: #FFFFFF;        /* Putih murni untuk latar */
            --dark-color: #000000;         /* Hitam murni untuk heading */
            --text-color: #212121;         /* Hitam pekat untuk teks utama */
            --section-padding: 80px 0;
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            color: var(--text-color);
            line-height: 1.6;
            overflow-x: hidden;
            background-color: #f9fafb;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        h1, h2, h3, h4 {
            margin-bottom: 20px;
            color: var(--primary-color);
            font-weight: 600;
        }
        
        h1 {
            font-size: 3.5rem;
            line-height: 1.2;
        }
        
        h2 {
            font-size: 2.5rem;
            position: relative;
            padding-bottom: 15px;
            margin-bottom: 40px;
            text-align: center;
        }
        
        h2:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 4px;
            background: linear-gradient(90deg, var(--secondary-color), var(--accent-color));
            border-radius: 2px;
        }
        
        h3 {
            font-size: 1.8rem;
            color: var(--secondary-color);
        }
        
        h4 {
            font-size: 1.4rem;
            margin-bottom: 10px;
            color: var(--dark-color);
        }
        
        p {
            margin-bottom: 20px;
            font-size: 1.1rem;
        }
        
        a {
            text-decoration: none;
            color: var(--secondary-color);
            transition: var(--transition);
        }
        
        a:hover {
            color: var(--accent-color);
        }
        
        .btn {
            display: inline-block;
            padding: 14px 32px;
            background: linear-gradient(45deg, var(--secondary-color), var(--accent-color));
            color: white;
            border-radius: 50px;
            font-weight: 600;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            font-size: 1rem;
            box-shadow: 0 4px 15px rgba(57, 73, 171, 0.3);
            position: relative;
            overflow: hidden;
            z-index: 1;
        }
        
        .btn:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.2);
            transform: translateX(-100%);
            transition: transform 0.6s;
            z-index: -1;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(57, 73, 171, 0.4);
        }
        
        .btn:hover:before {
            transform: translateX(0);
        }
        
        .btn-outline {
            background: transparent;
            border: 2px solid white;
            box-shadow: none;
        }
        
        .btn-outline:hover {
            background: white;
            color: var(--primary-color);
        }
        
        .section {
            padding: var(--section-padding);
            position: relative;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }
        
        /* Scroll Progress Bar */
        .progress-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: rgba(255, 255, 255, 0.1);
            z-index: 1001;
        }
        
        .progress-bar {
            height: 100%;
            background: linear-gradient(90deg, var(--secondary-color), var(--accent-color));
            width: 0;
            transition: width 0.3s ease;
        }
        
        /* Header Styles */
        header {
            background: rgba(13, 71, 161, 0.95); /* Menggunakan primary-color baru */
            backdrop-filter: blur(10px);
            color: white;
            padding: 15px 0;
            position: fixed;
            width: 100%;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
            transition: var(--transition);
        }
        
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }
        
        .logo-container {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            margin-right: 10px;
            transition: var(--transition);
            background: rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            position: relative;
        }
        
        .logo-container:hover {
            transform: rotate(15deg) scale(1.1);
            background: rgba(255, 255, 255, 0.2);
        }
        
        .logo-img {
            width: 100%;
            height: 100%;
            object-fit: contain;
            border-radius: 50%;
            background: white;
            padding: 3px;
        }
        
        .logo-fallback {
            color: var(--accent-color);
            font-size: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            width: 100%;
            height: 100%;
        }
        
        .nav-links {
            display: flex;
            list-style: none;
        }
        
        .nav-links li {
            margin-left: 30px;
            position: relative;
        }
        
        .nav-links a {
            color: white;
            font-weight: 500;
            padding-bottom: 5px;
            position: relative;
        }
        
        .nav-links a:after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 3px;
            background: var(--accent-color);
            transition: width 0.3s ease;
        }
        
        .nav-links a:hover:after {
            width: 100%;
        }
        
        .hamburger {
            display: none;
            cursor: pointer;
        }
        
        .hamburger i {
            font-size: 1.5rem;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, rgba(13, 71, 161, 0.9), rgba(0, 188, 212, 0.8)), url('https://images.unsplash.com/photo-1550745165-9bc0b252726f?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            height: 100vh;
            display: flex;
            align-items: center;
            color: white;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .hero:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiPjxkZWZzPjxwYXR0ZXJuIGlkPSJwYXR0ZXJuIiB3aWR0aD0iNDAiIGhlaWdodD0iNDAiIHBhdHRlcm5Vbml0cz0idXNlclNwYWNlT25Vc2UiIHBhdHRlcm5UcmFuc2Zvcm09InJvdGF0ZSg0NSkiPjxyZWN0IHg9IjAiIHk9IjAiIHdpZHRoPSIyMCIgaGVpZ2h0PSIyMCIgZmlsbD0icmdiYSgyNTUsIDI1NSwgMjU1LCAwLjAyKSIvPjwvcGF0dGVybj48L2RlZnM+PHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgZmlsbD0idXJsKCNwYXR0ZXJuKSIvPjwvc3ZnPg==');
            opacity: 0.3;
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
            animation: fadeInUp 1s ease;
        }
        
        .hero h1 {
            font-size: 4rem;
            margin-bottom: 20px;
            color: white;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        }
        
        .hero-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin-top: 40px;
        }
        
        /* Typing Effect */
        .typing-container {
            display: inline-block;
            margin-bottom: 20px;
            height: 40px;
        }
        
        .typing-effect {
            display: inline-block;
            border-right: 2px solid white;
            white-space: nowrap;
            overflow: hidden;
            font-size: 1.3rem;
            animation: blink-caret 0.75s step-end infinite;
        }
        
        /* WhatsApp Button */
        .whatsapp-button {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 60px;
            height: 60px;
            background-color: #25D366;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
            z-index: 1000;
            transition: all 0.3s ease;
        }
        
        .whatsapp-button:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.4);
        }
        
        .whatsapp-button i {
            color: white;
            font-size: 30px;
        }
        
/* Animasi untuk kartu experience */
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.experience-card:nth-child(1) {
    animation: fadeInUp 0.6s ease forwards;
    animation-delay: 0.1s;
}

.experience-card:nth-child(2) {
    animation: fadeInUp 0.6s ease forwards;
    animation-delay: 0.2s;
}

.experience-card:nth-child(3) {
    animation: fadeInUp 0.6s ease forwards;
    animation-delay: 0.3s;
}

.experience-card:nth-child(4) {
    animation: fadeInUp 0.6s ease forwards;
    animation-delay: 0.4s;
}

/* Responsif untuk layar lebih kecil */
@media (max-width: 992px) {
    .experience-cards {
        grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
        gap: 30px;
    }
}

@media (max-width: 768px) {
    .experience-cards {
        grid-template-columns: 1fr;
    }
    
    .experience-card {
        max-width: 500px;
        margin: 0 auto;
    }
}
        
        /* About Section */
        .about {
            background: linear-gradient(135deg, #f5f7fa 0%, #e4efe9 100%);
            position: relative;
        }
        
        .about:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://images.unsplash.com/photo-1518770660439-4636190af475?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            opacity: 0.05;
            z-index: 0;
        }
        
        .about-content {
            display: flex;
            gap: 50px;
            align-items: center;
            position: relative;
            z-index: 1;
        }
        
        .about-image {
            flex: 1;
            text-align: center;
            position: relative;
        }
        
        .image-frame {
            position: relative;
            display: inline-block;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
            transition: var(--transition);
            background: white;
            padding: 15px;
        }
        
        .image-frame:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
            border-radius: 15px;
            z-index: -1;
            transition: var(--transition);
            opacity: 0.7;
        }
        
        .image-frame:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.2);
        }
        
        .image-frame:hover:before {
            opacity: 0.9;
        }
        
        .image-frame img {
            display: block;
            width: 300px;
            height: 300px;
            object-fit: cover;
            border-radius: 8px;
            position: relative;
            z-index: 1;
        }
        
        .about-text {
            flex: 2;
        }
        
        .about-text p {
            margin-bottom: 25px;
            font-size: 1.1rem;
            line-height: 1.8;
            color: var(--text-color); /* Menggunakan warna teks baru */
        }
        
        /* Education Section */
        .education {
            background: linear-gradient(135deg, #e4efe9 0%, #f5f7fa 100%);
            position: relative;
        }
        
        .education:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            opacity: 0.05;
            z-index: 0;
        }
        
        .timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
        }
        
        .timeline::after {
            content: '';
            position: absolute;
            width: 6px;
            background: linear-gradient(to bottom, var(--secondary-color), var(--accent-color));
            top: 0;
            bottom: 0;
            left: 50%;
            margin-left: -3px;
            border-radius: 3px;
        }
        
        .timeline-item {
            padding: 10px 40px;
            position: relative;
            background-color: inherit;
            width: 50%;
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease;
        }
        
        .timeline-item.show {
            opacity: 1;
            transform: translateY(0);
        }
        
        .timeline-item::after {
            content: '';
            position: absolute;
            width: 25px;
            height: 25px;
            right: -17px;
            background-color: white;
            border: 4px solid var(--secondary-color);
            top: 15px;
            border-radius: 50%;
            z-index: 1;
            box-shadow: 0 0 0 4px rgba(57, 73, 171, 0.2);
        }
        
        .left {
            left: 0;
        }
        
        .right {
            left: 50%;
        }
        
        .left::before {
            content: " ";
            height: 0;
            position: absolute;
            top: 22px;
            width: 0;
            z-index: 1;
            right: 30px;
            border: medium solid white;
            border-width: 10px 0 10px 10px;
            border-color: transparent transparent transparent white;
        }
        
        .right::before {
            content: " ";
            height: 0;
            position: absolute;
            top: 22px;
            width: 0;
            z-index: 1;
            left: 30px;
            border: medium solid white;
            border-width: 10px 10px 10px 0;
            border-color: transparent white transparent transparent;
        }
        
        .right::after {
            left: -16px;
        }
        
        .timeline-content {
            padding: 20px 30px;
            background-color: white;
            position: relative;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            transition: var(--transition);
            color: var(--text-color); /* Menggunakan warna teks baru */
            font-weight: 500; /* Sedikit lebih tebal */
        }
        
        .timeline-content:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
        }
        
        .timeline-date {
            color: var(--accent-color);
            font-weight: 600;
            margin-bottom: 5px;
            font-size: 0.95rem;
        }
        
/* Experience Section */
.experience {
    background: linear-gradient(135deg, #f5f7fa 0%, #e4efe9 100%);
    position: relative;
    padding: 100px 0; /* Tambah padding atas dan bawah */
}

.experience:before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: url('https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80');
    background-size: cover;
    background-position: center;
    opacity: 0.05;
    z-index: 0;
}

.experience-cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); /* Lebar minimum sedikit lebih besar */
    gap: 40px; /* Jarak antar kartu lebih besar */
    position: relative;
    z-index: 1;
}

.experience-card {
    background-color: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1); /* Bayangan lebih halus */
    transition: all 0.4s ease; /* Transisi lebih halus */
    opacity: 0;
    transform: translateY(30px);
    border: 1px solid rgba(0, 0, 0, 0.05);
    display: flex;
    flex-direction: column;
    height: 100%; /* Pastikan kartu memiliki tinggi penuh */
}

.experience-card.show {
    opacity: 1;
    transform: translateY(0);
}

.experience-card:hover {
    transform: translateY(-15px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15); /* Bayangan lebih besar saat hover */
}

.card-header {
    padding: 25px;
    position: relative;
    overflow: hidden;
}

.card-header:before {
    content: '';
    position: absolute;
    top: -50%;
    right: -50%;
    width: 200%;
    height: 200%;
    background: rgba(255, 255, 255, 0.1);
    transform: rotate(45deg);
}

.card-body {
    padding: 25px;
    color: var(--text-color);
    flex-grow: 1; /* Biarkan konten tumbuh */
    display: flex;
    flex-direction: column;
}

.card-date {
    color: var(--accent-color);
    font-weight: 600;
    margin-bottom: 15px;
    display: flex;
    align-items: center;
    font-size: 0.95rem;
}

.card-date i {
    margin-right: 8px;
}

.card-body h4 {
    font-size: 1.3rem;
    margin-bottom: 15px;
    color: var(--dark-color);
    font-weight: 600;
}

.card-body p {
    margin-bottom: 15px;
    line-height: 1.7; /* Jarak baris lebih nyaman */
    text-align: justify;
    color: var(--text-color);
    font-size: 1rem;
}

.card-body p:last-child {
    margin-bottom: 0; /* Hilangkan margin bawah pada paragraf terakhir */
}
        
        /* Custom colors for experience titles - PERUBAHAN UTAMA */
        .it-support {
            color: #FFFFFF; /* Putih untuk kontras dengan latar biru */
        }
        
        .pt-pesona {
            color: #FFFFFF; /* Putih untuk kontras dengan latar hijau */
        }
        
        .virago-tech {
            color: #FFFFFF; /* Putih untuk kontras dengan latar merah */
        }
        
        .mevlana-center {
            color: #FFFFFF; /* Putih untuk kontras dengan latar ungu */
        }
        
        /* Skills Section */
        .skills {
            background: linear-gradient(135deg, #e4efe9 0%, #f5f7fa 100%);
            position: relative;
        }
        
        .skills:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://images.unsplash.com/photo-1485827404703-89b55fcc595e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            opacity: 0.05;
            z-index: 0;
        }
        
        .skills-container {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            position: relative;
            z-index: 1;
        }
        
        .skill-category {
            flex: 1;
            min-width: 300px;
            background-color: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            transition: var(--transition);
            opacity: 0;
            transform: translateY(30px);
        }
        
        .skill-category.show {
            opacity: 1;
            transform: translateY(0);
        }
        
        .skill-category:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
        }
        
        .skill-category h3 {
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 2px solid #f0f0f0;
            position: relative;
            color: var(--primary-color); /* Menggunakan warna primer baru */
        }
        
        .skill-category h3:after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 60px;
            height: 2px;
            background: linear-gradient(90deg, var(--secondary-color), var(--accent-color));
        }
        
        .skill-list {
            list-style: none;
        }
        
        .skill-item {
            margin-bottom: 15px;
            display: flex;
            align-items: flex-start;
            color: var(--text-color); /* Menggunakan warna teks baru */
        }
        
        .skill-icon {
            color: var(--secondary-color); /* Menggunakan warna sekunder baru */
            margin-right: 15px;
            font-size: 1.2rem;
            margin-top: 3px;
            font-weight: bold; /* Lebih tebal */
        }
        
        /* Projects Section */
        .projects {
            background: linear-gradient(135deg, #f5f7fa 0%, #e4efe9 100%);
            position: relative;
        }
        
        .projects:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            opacity: 0.05;
            z-index: 0;
        }
        
        .project-cards {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
            position: relative;
            z-index: 1;
        }
        
        .project-card {
            background-color: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            transition: var(--transition);
            opacity: 0;
            transform: translateY(30px);
        }
        
        .project-card.show {
            opacity: 1;
            transform: translateY(0);
        }
        
        .project-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
        }
        
        .project-image {
            height: 200px;
            background-size: cover;
            background-position: center;
            position: relative;
            overflow: hidden;
        }
        
        .project-image:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to bottom, rgba(0,0,0,0) 70%, rgba(0,0,0,0.7) 100%);
            opacity: 0;
            transition: var(--transition);
        }
        
        .project-card:hover .project-image:before {
            opacity: 1;
        }
        
        .project-content {
            padding: 25px;
            color: var(--text-color); /* Menggunakan warna teks baru */
        }
        
        .project-title {
            margin-bottom: 15px;
            color: var(--primary-color); /* Menggunakan warna primer baru */
            font-size: 1.3rem;
        }
        
        .project-description {
            margin-bottom: 20px;
            line-height: 1.6;
            color: var(--text-color); /* Menggunakan warna teks baru */
        }
        
        .project-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 20px;
        }
        
        .tag {
            background: linear-gradient(45deg, var(--secondary-color), var(--accent-color));
            color: white;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 500;
        }
        
        /* Contact Section */
        .contact {
            background: linear-gradient(135deg, #e4efe9 0%, #f5f7fa 100%);
            position: relative;
        }
        
        .contact:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://images.unsplash.com/photo-1516321318423-f06f85e504b3?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            opacity: 0.05;
            z-index: 0;
        }
        
        .contact-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            position: relative;
            z-index: 1;
        }
        
        .contact-card {
            background-color: white;
            border-radius: 15px;
            padding: 35px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            width: 250px;
            text-align: center;
            transition: var(--transition);
            opacity: 0;
            transform: translateY(30px);
        }
        
        .contact-card.show {
            opacity: 1;
            transform: translateY(0);
        }
        
        .contact-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
        }
        
        .contact-icon {
            font-size: 3rem;
            color: var(--accent-color); /* Menggunakan warna aksen baru */
            margin-bottom: 20px;
            transition: var(--transition);
        }
        
        .contact-card:hover .contact-icon {
            transform: scale(1.1);
        }
        
        .contact-card h4 {
            margin-bottom: 15px;
            color: var(--primary-color); /* Menggunakan warna primer baru */
            font-size: 1.2rem;
        }
        
        .contact-card p {
            margin-bottom: 0;
            font-size: 1rem;
            color: var(--text-color); /* Menggunakan warna teks baru */
        }
        
        /* Footer */
        footer {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 50px 0 30px;
            text-align: center;
        }
        
        .social-links {
            margin-bottom: 30px;
        }
        
        .social-links a {
            color: white;
            margin: 0 15px;
            font-size: 1.8rem;
            transition: var(--transition);
            display: inline-block;
        }
        
        .social-links a:hover {
            color: var(--accent-color);
            transform: translateY(-5px);
        }
        
        /* Responsive Styles */
        @media (max-width: 992px) {
            .about-content {
                flex-direction: column;
            }
            
            .about-image {
                margin-bottom: 30px;
            }
        }
        
        @media (max-width: 768px) {
            .nav-links {
                position: fixed;
                top: 70px;
                left: 0;
                width: 100%;
                background: rgba(13, 71, 161, 0.95); /* Menggunakan primary-color baru */
                backdrop-filter: blur(10px);
                flex-direction: column;
                align-items: center;
                padding: 20px 0;
                transform: translateY(-150%);
                transition: transform 0.5s ease;
                z-index: 999;
                box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            }
            
            .nav-links.active {
                transform: translateY(0);
            }
            
            .nav-links li {
                margin: 15px 0;
            }
            
            .hamburger {
                display: block;
            }
            
            .hero h1 {
                font-size: 3rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .timeline::after {
                left: 31px;
            }
            
            .timeline-item {
                width: 100%;
                padding-left: 70px;
                padding-right: 25px;
            }
            
            .timeline-item::before {
                left: 60px;
                border: medium solid white;
                border-width: 10px 10px 10px 0;
                border-color: transparent white transparent transparent;
            }
            
            .left::after, .right::after {
                left: 15px;
            }
            
            .right {
                left: 0%;
            }
            
            .contact-card {
                width: 100%;
                max-width: 300px;
            }
        }
        
        @media (max-width: 576px) {
            h1 {
                font-size: 2.5rem;
            }
            
            h2 {
                font-size: 2rem;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .btn {
                padding: 12px 25px;
                font-size: 0.9rem;
            }
            
            .image-frame img {
                width: 250px;
                height: 250px;
            }
            
            .logo-container {
                width: 35px;
                height: 35px;
            }
        }
    </style>
</head>
<body>
    <!-- Scroll Progress Bar -->
    <div class="progress-container">
        <div class="progress-bar" id="progressBar"></div>
    </div>

    <!-- Header -->
    <header>
        <div class="container">
            <nav class="navbar">
                <div class="logo">
                    <div class="logo-container">
                        <img src="https://z-cdn-media.chatglm.cn/files/edb28025-2e28-43ac-aefa-1cb19706a4ea_LOGO%20Alwy%20Mudzaky.png?auth_key=1790396660-3f160f9f3ec546b2ae8a97dff2646e50-0-7c52126088df28fade3f817a8d573952" alt="Logo Alwy Mudzaky" class="logo-img" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                        <div class="logo-fallback" style="display: none;">
                            <i class="fas fa-laptop-code"></i>
                        </div>
                    </div>
                    Alwy Mudzaky
                </div>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#home">Beranda</a></li>
                    <li><a href="#about">Tentang</a></li>
                    <li><a href="#education">Pendidikan</a></li>
                    <li><a href="#experience">Pengalaman</a></li>
                    <li><a href="#skills">Keahlian</a></li>
                    <li><a href="#projects">Proyek</a></li>
                    <li><a href="#contact">Kontak</a></li>
                </ul>
                <div class="hamburger" id="hamburger">
                    <i class="fas fa-bars"></i>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Alwy Mudzaky</h1>
            <div class="typing-container">
                <div class="typing-effect" id="typingText"></div>
            </div>
            <div class="hero-buttons">
                <a href="#projects" class="btn">Lihat Portfolio</a>
                <a href="#contact" class="btn btn-outline">Hubungi Saya</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section about">
        <div class="container">
            <div class="section-title">
                <h2>Tentang Saya</h2>
            </div>
            <div class="about-content">
                <div class="about-image">
                    <div class="image-frame">
                        <img src="https://z-cdn-media.chatglm.cn/files/a550cba4-1cd3-4267-aad0-06a6f410869e_Foto%20Alwy.jpg?auth_key=1790396660-b776337d498440929a8d35b4a0af5f62-0-5d11681d635f8c0bcd276454a93bb870" alt="Alwy Mudzaky">
                    </div>
                </div>
                <div class="about-text">
                    <p>Saya adalah seorang IT Support dan Edukator Teknologi dengan pengalaman lebih dari 4 tahun dalam menangani berbagai kebutuhan teknis dan edukatif. Keahlian saya mencakup troubleshooting hardware dan software pada PC maupun laptop, instalasi jaringan WiFi, pemasangan sistem CCTV, serta pengembangan solusi berbasis Arduino dan Python.</p>
                    <p>Saya juga aktif dalam pengelolaan laboratorium komputer, integrasi teknologi dalam pembelajaran, serta pengembangan sistem digital branding untuk sekolah, usaha kecil, dan personal brand.</p>
                    <p>Berpengalaman memberikan pelatihan teknologi, saya terbiasa menjelaskan hal teknis secara praktis dan mudah dipahami, baik untuk siswa, guru, maupun pengguna umum. Saya berkomitmen untuk terus belajar dan memberikan solusi teknologi yang efektif, efisien, dan berorientasi pada kebutuhan pengguna.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="section education">
        <div class="container">
            <div class="section-title">
                <h2>Pendidikan</h2>
            </div>
            <div class="timeline">
                <div class="timeline-item left">
                    <div class="timeline-content">
                        <div class="timeline-date">2024 - 2025</div>
                        <h3>Paket C/Jurusan IPS</h3>
                        <p>PKBM ROBIATUL ADAWIYAH</p>
                    </div>
                </div>
                <div class="timeline-item right">
                    <div class="timeline-content">
                        <div class="timeline-date">2017 - 2020</div>
                        <h3>Teknik Informatika</h3>
                        <p>Universitas Darussalam Gontor</p>
                    </div>
                </div>
                <div class="timeline-item left">
                    <div class="timeline-content">
                        <div class="timeline-date">2011 - 2017</div>
                        <h3>Pondok Modern</h3>
                        <p>Darussalam Gontor</p>
                    </div>
                </div>
				<div class="timeline-item right">
					<div class="timeline-content">
						<div class="timeline-date">2009 - 2011</div>
						<h3>SMP</h3>
						<p>SMPN 4 Jakarta Pusat</p>
                </div>
            </div>
            <div class="timeline-item left">
                <div class="timeline-content">
                    <div class="timeline-date">2003 - 2009</div>
                    <h3>SD</h3>
                    <p>SDN Mangga Dua Selatan 03 PG</p>
                </div>
            </div>
            </div>
        </div>
    </section>

    <!-- Experience Section -->
    <section id="experience" class="section experience">
        <div class="container">
            <div class="section-title">
                <h2>Pengalaman Kerja</h2>
            </div>
            <div class="experience-cards">
                <div class="experience-card">
                    <div class="card-header" style="background: linear-gradient(45deg, #1e88e5, #64b5f6);">
                        <h3 class="it-support">IT Support Khalifa IMS</h3>
                    </div>
                    <div class="card-body">
                        <div class="card-date"><i class="far fa-calendar-alt"></i> Agustus 2025 - Sekarang</div>
                        <h4>IT Support</h4>
                        <p>Sebagai IT Support di Khalifa IMS, saya bertanggung jawab atas seluruh infrastruktur teknologi informasi sekolah. Tugas utama saya meliputi pengelolaan website sekolah, pengembangan sistem pembelajaran digital (LMS), perawatan laboratorium komputer, manajemen jaringan internet dan WiFi, serta pemeliharaan sistem CCTV.</p>
                        <p>Saya juga memberikan pendampingan teknis kepada guru dan siswa dalam penggunaan teknologi untuk pembelajaran, serta memastikan semua sistem berjalan dengan optimal untuk mendukung kegiatan belajar mengajar dan administrasi sekolah.</p>
                    </div>
                </div>
                <div class="experience-card">
                    <div class="card-header" style="background: linear-gradient(45deg, #43a047, #66bb6a);">
                        <h3 class="pt-pesona">PT Pesona Edu Solution</h3>
                    </div>
                    <div class="card-body">
                        <div class="card-date"><i class="far fa-calendar-alt"></i> Juni 2022 - Juli 2025</div>
                        <h4>Guru serta Teknisi</h4>
                        <p>Di PT Pesona Edu Solution, saya berperan ganda sebagai guru teknologi dan teknisi. Sebagai guru, saya mengembangkan kurikulum teknologi untuk siswa SD dan SMP, serta menyusun modul pembelajaran berbasis proyek dengan Arduino dan logika pemrograman.</p>
                        <p>Sebagai teknisi, saya bertanggung jawab atas perawatan dan troubleshooting lebih dari 30 unit komputer, kolaborasi dengan guru untuk integrasi teknologi dalam pembelajaran, serta memberikan pelatihan dasar komputer dan internet kepada guru dan staf sekolah.</p>
                    </div>
                </div>
                <div class="experience-card">
                    <div class="card-header" style="background: linear-gradient(45deg, #e53935, #ef5350);">
                        <h3 class="virago-tech">Virago Tech Comp</h3>
                    </div>
                    <div class="card-body">
                        <div class="card-date"><i class="far fa-calendar-alt"></i> Mei 2020 - Mei 2021</div>
                        <h4>Teknisi Komputer serta Sales Online</h4>
                        <p>Di Virago Tech Comp, saya bekerja sebagai teknisi komputer dan sales online. Tugas saya meliputi instalasi jaringan WiFi dan sistem pengawasan CCTV untuk klien, desain dan pengelolaan toko online lintas platform, serta konsultasi kepada pelanggan terkait kebutuhan perangkat dan sistem IT.</p>
                        <p>Peran ini memungkinkan saya untuk menggabungkan keahlian teknis dengan kemampuan komunikasi dan penjualan, memberikan solusi komprehensif kepada pelanggan.</p>
                    </div>
                </div>
                <div class="experience-card">
                    <div class="card-header" style="background: linear-gradient(45deg, #8e24aa, #ab47bc);">
                        <h3 class="mevlana-center">Mevlana Qur'anic Center</h3>
                    </div>
                    <div class="card-body">
                        <div class="card-date"><i class="far fa-calendar-alt"></i> Juni 2021 - Juni 2022</div>
                        <h4>Guru Tahfidz & Branding Sosial Media</h4>
                        <p>Di Mevlana Qur'anic Center, saya mengajar program Tahfidz Juz 28–30 kepada siswa. Selain itu, saya juga bertanggung jawab atas branding sosial media lembaga, di mana saya membuat konten kampanye digital yang berhasil meningkatkan jangkauan hingga 3x lipat.</p>
                        <p>Saya juga menyediakan solusi teknis dalam perbaikan dan perawatan perangkat keras di lembaga, memastikan semua peralatan teknologi berfungsi dengan baik untuk mendukung kegiatan operasional.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="section skills">
        <div class="container">
            <div class="section-title">
                <h2>Keterampilan dan Keahlian</h2>
            </div>
            <div class="skills-container">
                <div class="skill-category">
                    <h3>Teknis & IT Support</h3>
                    <ul class="skill-list">
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Troubleshooting hardware dan software (PC & laptop)</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Perawatan dan manajemen laboratorium komputer</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Instalasi dan konfigurasi jaringan WiFi</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pemasangan dan pemeliharaan sistem CCTV</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Perbaikan sistem operasi dan perangkat keras</span>
                        </li>
                    </ul>
                </div>
                <div class="skill-category">
                    <h3>Programming & Elektronika</h3>
                    <ul class="skill-list">
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pemrograman dasar menggunakan Python</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pengembangan proyek berbasis Arduino</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pembuatan modul pembelajaran berbasis logika pemrograman</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Integrasi coding dasar dalam pendidikan SD dan SMP</span>
                        </li>
                    </ul>
                </div>
                <div class="skill-category">
                    <h3>Digital Marketing & Branding</h3>
                    <ul class="skill-list">
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pengelolaan media sosial (Instagram & YouTube)</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pembuatan konten kampanye digital</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Desain visual dan penulisan deskripsi produk toko online</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Optimasi penjualan di platform e-commerce</span>
                        </li>
                    </ul>
                </div>
                <div class="skill-category">
                    <h3>Pendidikan & Pelatihan</h3>
                    <ul class="skill-list">
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pengembangan kurikulum teknologi untuk jenjang SD dan SMP</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pengajaran Microsoft Office dan literasi digital</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Pelatihan dasar komputer dan internet untuk guru dan staf</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Kolaborasi lintas mata pelajaran untuk integrasi teknologi</span>
                        </li>
                        <li class="skill-item">
                            <i class="fas fa-check-circle skill-icon"></i>
                            <span>Mengajar program Tahfidz Juz 28–30</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="section projects">
        <div class="container">
            <div class="section-title">
                <h2>Proyek</h2>
            </div>
            <div class="project-cards">
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1592899677977-9c10ca588bbd?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');"></div>
                    <div class="project-content">
                        <h3 class="project-title">Pemasangan CCTV & Troubleshooting PC</h3>
                        <p class="project-description">Melaksanakan pemasangan sistem CCTV serta menangani troubleshooting perangkat komputer di lingkungan sekolah dan klien individu.</p>
                        <div class="project-tags">
                            <span class="tag">CCTV</span>
                            <span class="tag">Troubleshooting</span>
                            <span class="tag">Hardware</span>
                            <span class="tag">Software</span>
                        </div>
                        <p><strong>Hasil:</strong> Sistem pengawasan berjalan optimal dengan cakupan visual maksimal, meningkatkan keamanan lingkungan. Lebih dari 30 unit komputer berhasil diperbaiki dan distabilkan.</p>
                    </div>
                </div>
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1534665482403-a909d0d97c67?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');"></div>
                    <div class="project-content">
                        <h3 class="project-title">Pengembangan Sistem Arduino & Bel Otomatis Sekolah</h3>
                        <p class="project-description">Mengembangkan dua sistem berbasis Arduino, yaitu sensor kelembaban udara untuk ruangan tertutup dan sistem bel otomatis untuk kebutuhan operasional sekolah.</p>
                        <div class="project-tags">
                            <span class="tag">Arduino</span>
                            <span class="tag">Sensor</span>
                            <span class="tag">Otomasi</span>
                            <span class="tag">Pemrograman</span>
                        </div>
                        <p><strong>Hasil:</strong> Sistem kelembaban berhasil menjaga kestabilan udara pada ruang tertentu, meningkatkan kenyamanan. Bel otomatis berjalan sesuai jadwal harian, mengurangi ketergantungan operator manual hingga 100%.</p>
                    </div>
                </div>
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1574717024453-354056aafa98?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');"></div>
                    <div class="project-content">
                        <h3 class="project-title">Branding Digital & Pengelolaan Media Sosial</h3>
                        <p class="project-description">Mengembangkan strategi branding digital untuk lembaga pendidikan dan usaha kecil, dengan fokus pada peningkatan kehadiran online dan engagement audiens.</p>
                        <div class="project-tags">
                            <span class="tag">Branding</span>
                            <span class="tag">Media Sosial</span>
                            <span class="tag">Konten Digital</span>
                            <span class="tag">Marketing</span>
                        </div>
                        <p><strong>Hasil:</strong> Meningkatkan jangkauan media sosial hingga 3x lipat, meningkatkan interaksi dengan audiens, dan membangun citra brand yang konsisten dan profesional di platform digital.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section contact">
        <div class="container">
            <div class="section-title">
                <h2>Hubungi Saya</h2>
            </div>
            <div class="contact-container">
                <div class="contact-card">
                    <div class="contact-icon">
                        <i class="fas fa-phone-alt"></i>
                    </div>
                    <h4>Telepon</h4>
                    <p>+62 812-3456-7890</p>
                </div>
                <div class="contact-card">
                    <div class="contact-icon">
                        <i class="fas fa-envelope"></i>
                    </div>
                    <h4>Email</h4>
                    <p>alwy.mudzaky@email.com</p>
                </div>
                <div class="contact-card">
                    <div class="contact-icon">
                        <i class="fas fa-map-marker-alt"></i>
                    </div>
                    <h4>Lokasi</h4>
                    <p>Jakarta, Indonesia</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="social-links">
                <a href="#"><i class="fab fa-facebook"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-linkedin"></i></a>
                <a href="#"><i class="fab fa-github"></i></a>
            </div>
            <p>&copy; 2023 Alwy Mudzaky. All rights reserved.</p>
        </div>
    </footer>

    <!-- WhatsApp Button -->
    <a href="https://wa.me/6281234567890" class="whatsapp-button" target="_blank">
        <i class="fab fa-whatsapp"></i>
    </a>

    <script>
        // Typing Effect
        const typingText = document.getElementById('typingText');
        const texts = ['IT Support Specialist', 'Teknisi Komputer', 'Edukator Teknologi', 'Digital Marketer'];
        let textIndex = 0;
        let charIndex = 0;
        let isDeleting = false;
        let typingSpeed = 100;

        function type() {
            const currentText = texts[textIndex];
            
            if (isDeleting) {
                typingText.textContent = currentText.substring(0, charIndex - 1);
                charIndex--;
                typingSpeed = 50;
            } else {
                typingText.textContent = currentText.substring(0, charIndex + 1);
                charIndex++;
                typingSpeed = 100;
            }
            
            if (!isDeleting && charIndex === currentText.length) {
                isDeleting = true;
                typingSpeed = 1000; // Pause at end
            } else if (isDeleting && charIndex === 0) {
                isDeleting = false;
                textIndex = (textIndex + 1) % texts.length;
                typingSpeed = 500; // Pause before next text
            }
            
            setTimeout(type, typingSpeed);
        }

        // Start typing effect
        document.addEventListener('DOMContentLoaded', function() {
            type();
        });

        // Scroll Progress Bar
        window.addEventListener('scroll', function() {
            const scrollTop = document.documentElement.scrollTop || document.body.scrollTop;
            const scrollHeight = document.documentElement.scrollHeight - document.documentElement.clientHeight;
            const scrollPercent = (scrollTop / scrollHeight) * 100;
            document.getElementById('progressBar').style.width = scrollPercent + '%';
        });

        // Mobile Navigation
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.getElementById('navLinks');

        hamburger.addEventListener('click', function() {
            navLinks.classList.toggle('active');
        });

        // Close mobile menu when clicking on a link
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', function() {
                navLinks.classList.remove('active');
            });
        });

        // Animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -100px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('show');
                }
            });
        }, observerOptions);

        // Observe all elements with animation
        document.querySelectorAll('.timeline-item, .experience-card, .skill-category, .project-card, .contact-card').forEach(el => {
            observer.observe(el);
        });
    </script>
</body>
</html>
