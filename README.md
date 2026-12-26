import React from 'react';
import {AbsoluteFill, interpolate, spring, useCurrentFrame, useVideoConfig} from 'remotion';

export const MyComposition: React.FC = () => {
	const frame = useCurrentFrame();
	const {fps} = useVideoConfig();

	const pop = (start: number) =>
		spring({frame: frame - start, fps, config: {damping: 12, stiffness: 180}});

	const isAdmin = frame >= 300;
	const banFrame = frame - 390;
	const proFlyX = banFrame > 0 ? interpolate(banFrame, [0, 30], [0, 1200]) : 0;
	const proRotate = banFrame > 0 ? interpolate(banFrame, [0, 30], [0, 720]) : 0;
	const shake = frame >= 150 && frame < 290 ? Math.sin(frame * 1.5) * 10 : 0;

	let subtitle = 'HERKES ONUNLA DALGA GEÇTİ...';
	if (frame >= 150 && frame < 300) subtitle = 'AMA KİMSE GERÇEĞİ BİLMİYORDU!';
	if (frame >= 300 && frame < 450) subtitle = 'MEĞER OYUNUN YAPIMCISIYMIŞ!';
	if (frame >= 450) subtitle = 'ASLA GÖRÜNÜŞE ALDANMA! 🔥';

	return (
		<AbsoluteFill
			style={{
				background: isAdmin
					? 'radial-gradient(circle, #3b0000 0%, #09090b 100%)'
					: 'linear-gradient(180deg, #0ea5e9 0%, #38bdf8 65%, #22c55e 65%, #15803d 100%)',
				fontFamily: 'sans-serif',
				overflow: 'hidden',
				transform: `translateX(${shake}px)`,
			}}
		>
			{/* Üst Kanca Başlık */}
			<div
				style={{
					position: 'absolute',
					top: 130,
					width: '100%',
					textAlign: 'center',
					transform: `scale(${pop(0)})`,
				}}
			>
				<span
					style={{
						backgroundColor: isAdmin ? '#dc2626' : '#facc15',
						color: isAdmin ? '#fff' : '#000',
						padding: '16px 36px',
						borderRadius: 20,
						fontSize: 48,
						fontWeight: 900,
						boxShadow: '0 10px 30px rgba(0,0,0,0.5)',
					}}
				>
					{isAdmin ? '⚠️ ADMIN MODU AKTİF ⚠️' : 'ROBLOX: 0 ROBUX NOOB'}
				</span>
			</div>

			{/* Sohbet Balonu */}
			{frame >= 140 && frame < 440 && (
				<div
					style={{
						position: 'absolute',
						top: 430,
						left: '50%',
						transform: `translateX(-50%) scale(${pop(isAdmin ? 310 : 140)})`,
						backgroundColor: isAdmin ? '#991b1b' : '#ffffff',
						color: isAdmin ? '#ffffff' : '#111827',
						padding: '28px 44px',
						borderRadius: 28,
						border: '6px solid #000',
						fontSize: 42,
						fontWeight: 900,
						textAlign: 'center',
						width: '82%',
						boxShadow: '0 15px 35px rgba(0,0,0,0.4)',
					}}
				>
					{isAdmin
						? 'KOMUT: /BAN KING_PRO 💀'
						: 'KING_PRO: "EZİK NOOB, SUNUCUDAN ÇIK!"'}
				</div>
			)}

			{/* Karakterler Alanı */}
			<div
				style={{
					position: 'absolute',
					bottom: 480,
					width: '100%',
					display: 'flex',
					justifyContent: 'space-around',
					alignItems: 'flex-end',
				}}
			>
				{/* NOOB / ADMIN KARAKTERİ */}
				<div
					style={{
						display: 'flex',
						flexDirection: 'column',
						alignItems: 'center',
						transform: `scale(${pop(10) * (isAdmin ? 1.25 : 1)})`,
					}}
				>
					<div
						style={{
							color: isAdmin ? '#facc15' : '#fff',
							fontWeight: 900,
							fontSize: 34,
							marginBottom: 12,
							textShadow: '2px 2px 0 #000',
						}}
					>
						{isAdmin ? '👑 GAME CREATOR' : '0 ROBUX'}
					</div>
					{/* Kafa */}
					<div
						style={{
							width: 130,
							height: 130,
							backgroundColor: '#facc15',
							border: '6px solid #000',
							borderRadius: 16,
							display: 'flex',
							justifyContent: 'center',
							alignItems: 'center',
							gap: 24,
							boxShadow: isAdmin ? '0 0 40px #ef4444' : 'none',
						}}
					>
						<div style={{width: 22, height: 22, borderRadius: '50%', backgroundColor: isAdmin ? '#dc2626' : '#000'}} />
						<div style={{width: 22, height: 22, borderRadius: '50%', backgroundColor: isAdmin ? '#dc2626' : '#000'}} />
					</div>
					{/* Gövde */}
					<div
						style={{
							width: 190,
							height: 210,
							backgroundColor: isAdmin ? '#111827' : '#2563eb',
							border: '6px solid #000',
							borderRadius: 14,
						}}
					/>
					{/* Bacaklar */}
					<div style={{display: 'flex', gap: 10}}>
						<div style={{width: 85, height: 170, backgroundColor: '#16a34a', border: '6px solid #000'}} />
						<div style={{width: 85, height: 170, backgroundColor: '#16a34a', border: '6px solid #000'}} />
					</div>
				</div>

				{/* KING_PRO KARAKTERİ */}
				{frame >= 90 && (
					<div
						style={{
							display: 'flex',
							flexDirection: 'column',
							alignItems: 'center',
							transform: `translateX(${proFlyX}px) rotate(${proRotate}deg) scale(${pop(90)})`,
						}}
					>
						<div
							style={{
								color: '#facc15',
								fontWeight: 900,
								fontSize: 34,
								marginBottom: 12,
								textShadow: '2px 2px 0 #000',
							}}
						>
							💎 KING_PRO
						</div>
						<div
							style={{
								width: 130,
								height: 130,
								backgroundColor: '#fde047',
								border: '6px solid #000',
								borderRadius: 16,
								display: 'flex',
								justifyContent: 'center',
								alignItems: 'center',
								gap: 24,
							}}
						>
							<div style={{width: 22, height: 22, backgroundColor: '#000'}} />
							<div style={{width: 22, height: 22, backgroundColor: '#000'}} />
						</div>
						<div
							style={{
								width: 190,
								height: 210,
								backgroundColor: '#7c3aed',
								border: '6px solid #000',
								borderRadius: 14,
							}}
						/>
						<div style={{display: 'flex', gap: 10}}>
							<div style={{width: 85, height: 170, backgroundColor: '#1e1b4b', border: '6px solid #000'}} />
							<div style={{width: 85, height: 170, backgroundColor: '#1e1b4b', border: '6px solid #000'}} />
						</div>
					</div>
				)}
			</div>

			{/* Dinamik Alt Yazı */}
			<div
				style={{
					position: 'absolute',
					bottom: 180,
					width: '100%',
					padding: '0 40px',
					textAlign: 'center',
				}}
			>
				<div
					style={{
						backgroundColor: 'rgba(0,0,0,0.85)',
						color: '#ffffff',
						padding: '26px 30px',
						borderRadius: 24,
						fontSize: 54,
						fontWeight: 900,
						border: '4px solid #facc15',
						lineHeight: 1.2,
					}}
				>
					{subtitle}
				</div>
			</div>
		</AbsoluteFill>
	);
};

