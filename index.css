import { useState, useEffect, useRef, useCallback, Suspense, useMemo } from 'react';
import { Canvas, useFrame, useThree } from '@react-three/fiber';
import {
  Stars,
  Float,
  Sphere,
  Ring,
  Box,
  MeshDistortMaterial,
  MeshWobbleMaterial,
  useTexture,
  Environment,
  OrbitControls,
  PerspectiveCamera,
  Html,
  Text3D,
  Center,
} from '@react-three/drei';
import { motion, AnimatePresence, useScroll, useTransform, useMotionValue, useSpring } from 'framer-motion';
import * as THREE from 'three';
import {
  Brain,
  Cpu,
  Shield,
  Eye,
  Network,
  Zap,
  Globe,
  Rocket,
  ChevronDown,
  Menu,
  X,
  ArrowUp,
  MessageCircle,
  Send,
  Mail,
  MapPin,
  Phone,
  Twitter,
  Github,
  Linkedin,
  Instagram,
  ChevronLeft,
  ChevronRight,
  Plus,
  Minus,
  Star,
  Sparkles,
  Atom,
  Bot,
  Lock,
  Activity,
} from 'lucide-react';

// ============================================
// THEME CONSTANTS
// ============================================
const THEME = {
  bg: '#030712',
  primary: '#00F5FF',
  secondary: '#7B2FF7',
  accent: '#3B82F6',
  glass: 'rgba(255, 255, 255, 0.08)',
};

// ============================================
// 3D COMPONENTS
// ============================================

// Animated Stars Background
const AnimatedStars = () => {
  const starsRef = useRef<THREE.Points>(null);

  useFrame((state) => {
    if (starsRef.current) {
      starsRef.current.rotation.x = state.clock.elapsedTime * 0.01;
      starsRef.current.rotation.y = state.clock.elapsedTime * 0.015;
    }
  });

  return <Stars ref={starsRef} radius={300} depth={100} count={10000} factor={6} saturation={0} fade speed={1} />;
};

// Nebula Particles
const NebulaParticles = () => {
  const particlesRef = useRef<THREE.Points>(null);
  const count = 5000;

  const positions = useMemo(() => {
    const pos = new Float32Array(count * 3);
    for (let i = 0; i < count; i++) {
      const theta = Math.random() * Math.PI * 2;
      const phi = Math.acos(2 * Math.random() - 1);
      const radius = 50 + Math.random() * 150;
      pos[i * 3] = radius * Math.sin(phi) * Math.cos(theta);
      pos[i * 3 + 1] = radius * Math.sin(phi) * Math.sin(theta);
      pos[i * 3 + 2] = radius * Math.cos(phi);
    }
    return pos;
  }, []);

  const colors = useMemo(() => {
    const cols = new Float32Array(count * 3);
    const color1 = new THREE.Color(THEME.primary);
    const color2 = new THREE.Color(THEME.secondary);
    const color3 = new THREE.Color(THEME.accent);
    for (let i = 0; i < count; i++) {
      const mixFactor = Math.random();
      const color = mixFactor < 0.33 ? color1 : mixFactor < 0.66 ? color2 : color3;
      cols[i * 3] = color.r;
      cols[i * 3 + 1] = color.g;
      cols[i * 3 + 2] = color.b;
    }
    return cols;
  }, []);

  useFrame((state) => {
    if (particlesRef.current) {
      particlesRef.current.rotation.y = state.clock.elapsedTime * 0.02;
      const positions = particlesRef.current.geometry.attributes.position.array as Float32Array;
      for (let i = 0; i < count; i++) {
        positions[i * 3 + 1] += Math.sin(state.clock.elapsedTime + i * 0.1) * 0.01;
      }
      particlesRef.current.geometry.attributes.position.needsUpdate = true;
    }
  });

  return (
    <points ref={particlesRef}>
      <bufferGeometry>
        <bufferAttribute attach="attributes-position" count={count} array={positions} itemSize={3} />
        <bufferAttribute attach="attributes-color" count={count} array={colors} itemSize={3} />
      </bufferGeometry>
      <pointsMaterial size={0.5} vertexColors transparent opacity={0.8} sizeAttenuation />
    </points>
  );
};

// Holographic AI Core
const AICore = ({ mousePosition }: { mousePosition: { x: number; y: number } }) => {
  const coreRef = useRef<THREE.Group>(null);
  const innerRef = useRef<THREE.Mesh>(null);
  const ringsRef = useRef<THREE.Group>(null);

  useFrame((state) => {
    if (coreRef.current) {
      coreRef.current.rotation.y = state.clock.elapsedTime * 0.2;
      coreRef.current.position.x = THREE.MathUtils.lerp(
        coreRef.current.position.x,
        mousePosition.x * 0.5,
        0.05
      );
      coreRef.current.position.y = THREE.MathUtils.lerp(
        coreRef.current.position.y,
        mousePosition.y * 0.3,
        0.05
      );
    }
    if (innerRef.current) {
      innerRef.current.rotation.x = state.clock.elapsedTime * 0.5;
      innerRef.current.rotation.z = state.clock.elapsedTime * 0.3;
      const scale = 1 + Math.sin(state.clock.elapsedTime * 2) * 0.05;
      innerRef.current.scale.setScalar(scale);
    }
    if (ringsRef.current) {
      ringsRef.current.children.forEach((ring, i) => {
        ring.rotation.x = state.clock.elapsedTime * (0.3 + i * 0.1);
        ring.rotation.y = state.clock.elapsedTime * (0.2 + i * 0.05);
      });
    }
  });

  const ringColors = [THEME.primary, THEME.secondary, THEME.accent];

  return (
    <Float speed={2} rotationIntensity={0.5} floatIntensity={1}>
      <group ref={coreRef} position={[0, 0, 0]}>
        {/* Inner Core */}
        <mesh ref={innerRef}>
          <icosahedronGeometry args={[1, 2]} />
          <MeshDistortMaterial
            color={THEME.primary}
            emissive={THEME.primary}
            emissiveIntensity={2}
            distort={0.3}
            speed={2}
            transparent
            opacity={0.9}
          />
        </mesh>

        {/* Outer Glow */}
        <Sphere args={[1.3, 32, 32]}>
          <meshBasicMaterial color={THEME.primary} transparent opacity={0.1} />
        </Sphere>

        {/* Holographic Rings */}
        <group ref={ringsRef}>
          {ringColors.map((color, i) => (
            <Ring key={i} args={[1.8 + i * 0.4, 2 + i * 0.4, 64]} position={[0, 0, 0]}>
              <meshBasicMaterial color={color} transparent opacity={0.4} side={THREE.DoubleSide} />
            </Ring>
          ))}
        </group>

        {/* Energy Points */}
        {[...Array(8)].map((_, i) => {
          const angle = (i / 8) * Math.PI * 2;
          return (
            <mesh key={i} position={[Math.cos(angle) * 2.5, Math.sin(angle) * 2.5, 0]}>
              <sphereGeometry args={[0.05, 16, 16]} />
              <meshBasicMaterial color={THEME.primary} />
            </mesh>
          );
        })}
      </group>
    </Float>
  );
};

// Energy Waves
const EnergyWaves = () => {
  const wavesRef = useRef<THREE.Group>(null);

  useFrame((state) => {
    if (wavesRef.current) {
      wavesRef.current.rotation.z = state.clock.elapsedTime * 0.1;
    }
  });

  return (
    <group ref={wavesRef}>
      {[...Array(3)].map((_, i) => (
        <Ring
          key={i}
          args={[3 + i * 0.5, 3.1 + i * 0.5, 64]}
          position={[0, 0, -1]}
        >
          <meshBasicMaterial
            color={THEME.primary}
            transparent
            opacity={0.1 - i * 0.02}
            side={THREE.DoubleSide}
          />
        </Ring>
      ))}
    </group>
  );
};

// Light Rays
const LightRays = () => {
  return (
    <group>
      <mesh position={[0, 0, -5]} rotation={[0, 0, Math.PI / 6]}>
        <planeGeometry args={[0.5, 20]} />
        <meshBasicMaterial color={THEME.primary} transparent opacity={0.1} side={THREE.DoubleSide} />
      </mesh>
      <mesh position={[0, 0, -5]} rotation={[0, 0, -Math.PI / 6]}>
        <planeGeometry args={[0.5, 20]} />
        <meshBasicMaterial color={THEME.secondary} transparent opacity={0.1} side={THREE.DoubleSide} />
      </mesh>
    </group>
  );
};

// 3D Earth Component
const Earth3D = () => {
  const earthRef = useRef<THREE.Group>(null);

  useFrame((state) => {
    if (earthRef.current) {
      earthRef.current.rotation.y = state.clock.elapsedTime * 0.1;
    }
  });

  return (
    <Float speed={1.5} rotationIntensity={0.2} floatIntensity={0.5}>
      <group ref={earthRef}>
        {/* Earth */}
        <Sphere args={[2, 64, 64]}>
          <meshPhongMaterial color="#1a4a7a" emissive="#003366" emissiveIntensity={0.2} />
        </Sphere>

        {/* Atmosphere */}
        <Sphere args={[2.1, 64, 64]}>
          <meshBasicMaterial color={THEME.primary} transparent opacity={0.1} />
        </Sphere>

        {/* Cloud Layer */}
        <Sphere args={[2.05, 32, 32]}>
          <meshPhongMaterial color="#ffffff" transparent opacity={0.15} />
        </Sphere>

        {/* Orbit Lines */}
        {[...Array(3)].map((_, i) => (
          <Ring
            key={i}
            args={[2.5 + i * 0.3, 2.52 + i * 0.3, 64]}
            rotation={[Math.PI / 2 + (i * Math.PI) / 8, 0, 0]}
          >
            <meshBasicMaterial color={THEME.primary} transparent opacity={0.3} side={THREE.DoubleSide} />
          </Ring>
        ))}

        {/* Satellites */}
        {[...Array(4)].map((_, i) => {
          const angle = (i / 4) * Math.PI * 2;
          const radius = 3;
          return (
            <mesh key={i} position={[Math.cos(angle) * radius, 0, Math.sin(angle) * radius]}>
              <boxGeometry args={[0.1, 0.1, 0.1]} />
              <meshBasicMaterial color={THEME.primary} />
            </mesh>
          );
        })}
      </group>
    </Float>
  );
};

// Humanoid Robot Component
const HumanoidRobot = () => {
  const robotRef = useRef<THREE.Group>(null);
  const headRef = useRef<THREE.Mesh>(null);
  const { viewport } = useThree();

  useFrame((state) => {
    if (robotRef.current) {
      robotRef.current.position.y = Math.sin(state.clock.elapsedTime * 0.5) * 0.1;
    }
    if (headRef.current) {
      headRef.current.rotation.y = Math.sin(state.clock.elapsedTime * 0.3) * 0.2;
      headRef.current.rotation.x = Math.sin(state.clock.elapsedTime * 0.2) * 0.1;
    }
  });

  return (
    <Float speed={1} rotationIntensity={0.1} floatIntensity={0.3}>
      <group ref={robotRef} scale={1.5}>
        {/* Head */}
        <mesh ref={headRef} position={[0, 2.2, 0]}>
          <boxGeometry args={[0.8, 0.9, 0.7]} />
          <meshStandardMaterial color="#1a1a2e" metalness={0.9} roughness={0.1} />
          {/* Eyes */}
          <mesh position={[-0.2, 0.1, 0.35]}>
            <sphereGeometry args={[0.08, 16, 16]} />
            <meshBasicMaterial color={THEME.primary} />
          </mesh>
          <mesh position={[0.2, 0.1, 0.35]}>
            <sphereGeometry args={[0.08, 16, 16]} />
            <meshBasicMaterial color={THEME.primary} />
          </mesh>
          {/* Antenna */}
          <mesh position={[0, 0.55, 0]}>
            <cylinderGeometry args={[0.02, 0.02, 0.3]} />
            <meshBasicMaterial color={THEME.secondary} />
          </mesh>
        </mesh>

        {/* Neck */}
        <mesh position={[0, 1.7, 0]}>
          <cylinderGeometry args={[0.15, 0.2, 0.3]} />
          <meshStandardMaterial color="#1a1a2e" metalness={0.9} roughness={0.1} />
        </mesh>

        {/* Torso */}
        <mesh position={[0, 0.8, 0]}>
          <boxGeometry args={[1.2, 1.5, 0.5]} />
          <meshStandardMaterial color="#1a1a2e" metalness={0.9} roughness={0.1} />
          {/* Core */}
          <mesh position={[0, 0.2, 0.26]}>
            <circleGeometry args={[0.2, 32]} />
            <meshBasicMaterial color={THEME.primary} />
          </mesh>
        </mesh>

        {/* Arms */}
        {[-1, 1].map((side) => (
          <group key={side}>
            <mesh position={[side * 0.85, 1.2, 0]}>
              <sphereGeometry args={[0.15, 16, 16]} />
              <meshStandardMaterial color="#1a1a2e" metalness={0.9} roughness={0.1} />
            </mesh>
            <mesh position={[side * 1, 0.6, 0]} rotation={[0, 0, side * 0.2]}>
              <boxGeometry args={[0.2, 0.8, 0.2]} />
              <meshStandardMaterial color="#1a1a2e" metalness={0.9} roughness={0.1} />
            </mesh>
          </group>
        ))}

        {/* Legs */}
        {[-1, 1].map((side) => (
          <mesh key={side} position={[side * 0.35, -0.3, 0]}>
            <boxGeometry args={[0.25, 1.2, 0.25]} />
            <meshStandardMaterial color="#1a1a2e" metalness={0.9} roughness={0.1} />
          </mesh>
        ))}

        {/* Platform */}
        <mesh position={[0, -1, 0]}>
          <cylinderGeometry args={[0.8, 1, 0.1, 32]} />
          <meshBasicMaterial color={THEME.primary} transparent opacity={0.3} />
        </mesh>
      </group>
    </Float>
  );
};

// Floating Holographic Cards 3D
const HolographicCard3D = ({ position, color, children }: { position: [number, number, number]; color: string; children: React.ReactNode }) => {
  const cardRef = useRef<THREE.Group>(null);

  useFrame((state) => {
    if (cardRef.current) {
      cardRef.current.rotation.y = Math.sin(state.clock.elapsedTime + position[0]) * 0.1;
      cardRef.current.position.y = position[1] + Math.sin(state.clock.elapsedTime * 0.5 + position[0]) * 0.2;
    }
  });

  return (
    <Float speed={2} rotationIntensity={0.2} floatIntensity={0.5}>
      <group ref={cardRef} position={position}>
        <Html transform distanceFactor={10} style={{ width: '200px', pointerEvents: 'auto' }}>
          {children}
        </Html>
      </group>
    </Float>
  );
};

// ============================================
// UI COMPONENTS
// ============================================

// Loading Screen
const LoadingScreen = ({ isLoading }: { isLoading: boolean }) => {
  return (
    <AnimatePresence>
      {isLoading && (
        <motion.div
          className="loading-screen"
          initial={{ opacity: 1 }}
          exit={{ opacity: 0 }}
          transition={{ duration: 0.5 }}
        >
          <div className="text-center">
            <div className="relative w-32 h-32 mx-auto mb-8">
              <motion.div
                className="absolute inset-0 rounded-full border-2"
                style={{ borderColor: THEME.primary }}
                animate={{ rotate: 360 }}
                transition={{ duration: 2, repeat: Infinity, ease: 'linear' }}
              />
              <motion.div
                className="absolute inset-2 rounded-full border-2"
                style={{ borderColor: THEME.secondary }}
                animate={{ rotate: -360 }}
                transition={{ duration: 3, repeat: Infinity, ease: 'linear' }}
              />
              <motion.div
                className="absolute inset-4 rounded-full border-2"
                style={{ borderColor: THEME.accent }}
                animate={{ rotate: 360 }}
                transition={{ duration: 4, repeat: Infinity, ease: 'linear' }}
              />
              <Brain
                className="absolute inset-0 m-auto w-12 h-12"
                style={{ color: THEME.primary }}
              />
            </div>
            <motion.h2
              className="font-orbitron text-3xl gradient-text"
              animate={{ opacity: [0.5, 1, 0.5] }}
              transition={{ duration: 2, repeat: Infinity }}
            >
              NEURACORE 2050
            </motion.h2>
            <p className="text-gray-400 mt-4 font-poppins">Initializing Neural Interface...</p>
          </div>
        </motion.div>
      )}
    </AnimatePresence>
  );
};

// Scroll Progress Bar
const ScrollProgress = () => {
  const { scrollYProgress } = useScroll();
  const scaleX = useSpring(scrollYProgress, { stiffness: 100, damping: 30 });

  return (
    <motion.div
      className="fixed top-0 left-0 right-0 h-1 z-50 origin-left"
      style={{
        scaleX,
        background: `linear-gradient(90deg, ${THEME.primary}, ${THEME.secondary}, ${THEME.accent})`,
      }}
    />
  );
};

// Mouse Spotlight
const MouseSpotlight = () => {
  const mouseX = useMotionValue(0);
  const mouseY = useMotionValue(0);

  useEffect(() => {
    const handleMouseMove = (e: MouseEvent) => {
      mouseX.set(e.clientX);
      mouseY.set(e.clientY);
    };

    window.addEventListener('mousemove', handleMouseMove);
    return () => window.removeEventListener('mousemove', handleMouseMove);
  }, [mouseX, mouseY]);

  return (
    <motion.div
      className="cursor-spotlight hidden lg:block"
      style={{
        left: mouseX,
        top: mouseY,
      }}
    />
  );
};

// Cursor Glow
const CursorGlow = () => {
  const mouseX = useMotionValue(0);
  const mouseY = useMotionValue(0);

  useEffect(() => {
    const handleMouseMove = (e: MouseEvent) => {
      mouseX.set(e.clientX);
      mouseY.set(e.clientY);
    };

    window.addEventListener('mousemove', handleMouseMove);
    return () => window.removeEventListener('mousemove', handleMouseMove);
  }, [mouseX, mouseY]);

  return (
    <motion.div
      className="cursor-glow hidden lg:block"
      style={{
        left: mouseX,
        top: mouseY,
      }}
    />
  );
};

// Navigation
const Navigation = () => {
  const [isOpen, setIsOpen] = useState(false);
  const [scrolled, setScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 50);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  const navLinks = ['Home', 'Technology', 'Earth', 'Robot', 'Timeline', 'Gallery', 'Contact'];

  return (
    <motion.nav
      className={`fixed top-0 left-0 right-0 z-40 transition-all duration-300 ${scrolled ? 'glass py-3' : 'py-5'}`}
      initial={{ y: -100 }}
      animate={{ y: 0 }}
      transition={{ duration: 0.5 }}
    >
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center justify-between">
          <motion.a
            href="#"
            className="flex items-center gap-3"
            whileHover={{ scale: 1.05 }}
            whileTap={{ scale: 0.95 }}
          >
            <motion.div
              animate={{ rotate: 360 }}
              transition={{ duration: 20, repeat: Infinity, ease: 'linear' }}
            >
              <Brain className="w-10 h-10" style={{ color: THEME.primary }} />
            </motion.div>
            <span className="font-orbitron text-2xl font-bold gradient-text">NEURACORE</span>
          </motion.a>

          <div className="hidden lg:flex items-center gap-8">
            {navLinks.map((link, i) => (
              <motion.a
                key={link}
                href={`#${link.toLowerCase()}`}
                className="font-poppins text-gray-300 hover:text-cyan-400 transition-colors relative group"
                initial={{ opacity: 0, y: -20 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ delay: i * 0.1 }}
              >
                {link}
                <motion.span
                  className="absolute bottom-0 left-0 w-0 h-0.5 bg-gradient-to-r from-cyan-400 to-purple-500"
                  style={{ background: `linear-gradient(90deg, ${THEME.primary}, ${THEME.secondary})` }}
                  whileHover={{ width: '100%' }}
                />
              </motion.a>
            ))}
          </div>

          <motion.button
            className="lg:hidden text-white p-2 rounded-lg glass"
            onClick={() => setIsOpen(!isOpen)}
            whileTap={{ scale: 0.9 }}
          >
            {isOpen ? <X className="w-6 h-6" /> : <Menu className="w-6 h-6" />}
          </motion.button>
        </div>

        <AnimatePresence>
          {isOpen && (
            <motion.div
              className="lg:hidden mt-4 glass-card rounded-xl overflow-hidden"
              initial={{ opacity: 0, height: 0 }}
              animate={{ opacity: 1, height: 'auto' }}
              exit={{ opacity: 0, height: 0 }}
            >
              {navLinks.map((link, i) => (
                <motion.a
                  key={link}
                  href={`#${link.toLowerCase()}`}
                  className="block px-6 py-4 font-poppins text-gray-300 hover:text-cyan-400 hover:bg-white/5 transition-all"
                  initial={{ x: -20, opacity: 0 }}
                  animate={{ x: 0, opacity: 1 }}
                  transition={{ delay: i * 0.05 }}
                  onClick={() => setIsOpen(false)}
                >
                  {link}
                </motion.a>
              ))}
            </motion.div>
          )}
        </AnimatePresence>
      </div>
    </motion.nav>
  );
};

// Hero Section
const HeroSection = () => {
  const [mousePosition, setMousePosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMouseMove = (e: MouseEvent) => {
      setMousePosition({
        x: (e.clientX / window.innerWidth) * 2 - 1,
        y: -(e.clientY / window.innerHeight) * 2 + 1,
      });
    };

    window.addEventListener('mousemove', handleMouseMove);
    return () => window.removeEventListener('mousemove', handleMouseMove);
  }, []);

  return (
    <section id="home" className="relative h-screen w-full overflow-hidden">
      {/* 3D Canvas */}
      <div className="absolute inset-0">
        <Canvas dpr={[1, 2]} gl={{ antialias: true, alpha: true }}>
          <PerspectiveCamera makeDefault position={[0, 0, 10]} fov={60} />
          <ambientLight intensity={0.1} />
          <pointLight position={[10, 10, 10]} intensity={1} color={THEME.primary} />
          <pointLight position={[-10, -10, -10]} intensity={0.5} color={THEME.secondary} />

          <Suspense fallback={null}>
            <AnimatedStars />
            <NebulaParticles />
            <AICore mousePosition={mousePosition} />
            <EnergyWaves />
            <LightRays />
          </Suspense>
        </Canvas>
      </div>

      {/* Overlay Content */}
      <div className="relative z-10 h-full flex flex-col items-center justify-center text-center px-4">
        <motion.div
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8 }}
        >
          <motion.div
            className="inline-flex items-center gap-2 px-4 py-2 glass-card rounded-full mb-8"
            animate={{ boxShadow: [`0 0 20px ${THEME.primary}40`, `0 0 40px ${THEME.primary}80`, `0 0 20px ${THEME.primary}40`] }}
            transition={{ duration: 2, repeat: Infinity }}
          >
            <Sparkles className="w-4 h-4" style={{ color: THEME.primary }} />
            <span className="text-sm font-poppins text-gray-300">Artificial Intelligence Beyond Imagination</span>
          </motion.div>

          <motion.h1
            className="font-orbitron text-5xl md:text-7xl lg:text-8xl font-black mb-6"
            initial={{ opacity: 0, scale: 0.9 }}
            animate={{ opacity: 1, scale: 1 }}
            transition={{ duration: 0.8, delay: 0.2 }}
          >
            <span className="block text-white">ENTER THE</span>
            <motion.span
              className="block gradient-text"
              animate={{ backgroundPosition: ['0%', '100%', '0%'] }}
              transition={{ duration: 5, repeat: Infinity }}
            >
              FUTURE
            </motion.span>
          </motion.h1>

          <motion.p
            className="text-gray-400 text-xl md:text-2xl font-poppins max-w-3xl mx-auto mb-12"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            transition={{ delay: 0.4 }}
          >
            Where Artificial Intelligence Meets Human Evolution
          </motion.p>

          <motion.div
            className="flex flex-col sm:flex-row gap-4 justify-center"
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ delay: 0.6 }}
          >
            <motion.a
              href="#technology"
              className="btn-magnetic px-8 py-4 rounded-xl font-orbitron font-semibold text-white relative overflow-hidden group"
              style={{
                background: `linear-gradient(135deg, ${THEME.primary}, ${THEME.secondary})`,
              }}
              whileHover={{ scale: 1.05 }}
              whileTap={{ scale: 0.95 }}
            >
              <span className="relative z-10 flex items-center gap-2 justify-center">
                <Rocket className="w-5 h-5" />
                Launch AI
              </span>
              <motion.div
                className="absolute inset-0"
                style={{ background: `linear-gradient(135deg, ${THEME.secondary}, ${THEME.accent})` }}
                initial={{ x: '-100%' }}
                whileHover={{ x: 0 }}
                transition={{ duration: 0.3 }}
              />
            </motion.a>

            <motion.a
              href="#earth"
              className="btn-magnetic px-8 py-4 glass neon-border rounded-xl font-orbitron font-semibold text-cyan-400"
              whileHover={{ scale: 1.05 }}
              whileTap={{ scale: 0.95 }}
            >
              <span className="flex items-center gap-2 justify-center">
                <Globe className="w-5 h-5" />
                Explore Technology
              </span>
            </motion.a>
          </motion.div>
        </motion.div>

        <motion.div
          className="absolute bottom-8"
          animate={{ y: [0, 10, 0] }}
          transition={{ duration: 1.5, repeat: Infinity }}
        >
          <ChevronDown className="w-8 h-8" style={{ color: THEME.primary }} />
        </motion.div>
      </div>

      {/* Gradient Overlay */}
      <div className="absolute bottom-0 left-0 right-0 h-32 bg-gradient-to-t from-[#030712] to-transparent" />
    </section>
  );
};

// Earth Section
const EarthSection = () => {
  return (
    <section id="earth" className="section-padding relative overflow-hidden">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid lg:grid-cols-2 gap-16 items-center">
          {/* 3D Earth */}
          <motion.div
            className="relative h-[500px]"
            initial={{ opacity: 0, x: -50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.8 }}
          >
            <Canvas dpr={[1, 2]}>
              <PerspectiveCamera makeDefault position={[0, 0, 8]} />
              <ambientLight intensity={0.2} />
              <pointLight position={[10, 10, 10]} intensity={1} color={THEME.primary} />
              <Suspense fallback={null}>
                <Earth3D />
              </Suspense>
            </Canvas>
          </motion.div>

          {/* Content */}
          <motion.div
            initial={{ opacity: 0, x: 50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.8 }}
          >
            <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-6">
              <span className="text-white">GLOBAL NEURAL</span>
              <span className="gradient-text"> NETWORK</span>
            </h2>
            <p className="text-gray-400 font-poppins text-lg mb-8 leading-relaxed">
              Our AI systems are deployed across research facilities worldwide, creating a unified neural network that processes over 1 billion data points per second.
            </p>
            <div className="grid grid-cols-2 gap-4">
              {[
                { value: '100+', label: 'Countries' },
                { value: '500+', label: 'Research Labs' },
                { value: '10M+', label: 'Neural Nodes' },
                { value: '99.9%', label: 'Uptime' },
              ].map((stat, i) => (
                <motion.div
                  key={i}
                  className="glass-card rounded-xl p-6 text-center"
                  initial={{ opacity: 0, y: 20 }}
                  whileInView={{ opacity: 1, y: 0 }}
                  viewport={{ once: true }}
                  transition={{ delay: i * 0.1 }}
                >
                  <div className="font-orbitron text-2xl font-bold gradient-text">{stat.value}</div>
                  <div className="text-gray-400 text-sm mt-2">{stat.label}</div>
                </motion.div>
              ))}
            </div>
          </motion.div>
        </div>
      </div>
    </section>
  );
};

// Robot Section
const RobotSection = () => {
  return (
    <section id="robot" className="section-padding relative overflow-hidden py-20">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid lg:grid-cols-2 gap-16 items-center">
          {/* Content */}
          <motion.div
            className="order-2 lg:order-1"
            initial={{ opacity: 0, x: -50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.8 }}
          >
            <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-6">
              <span className="text-white">NEXT-GEN</span>
              <span className="gradient-text"> HUMANOID</span>
            </h2>
            <p className="text-gray-400 font-poppins text-lg mb-8 leading-relaxed">
              Our humanoid robots feature advanced AI cognition, human-like movement capabilities, and seamless neural integration for unprecedented collaboration between humans and machines.
            </p>

            <div className="space-y-4">
              {[
                { icon: <Brain />, title: 'Neural Processing', desc: 'Real-time cognitive processing' },
                { icon: <Activity />, title: 'Human-Like Movement', desc: 'Advanced motor control' },
                { icon: <Eye />, title: 'Visual Recognition', desc: 'Multi-spectral perception' },
              ].map((feature, i) => (
                <motion.div
                  key={i}
                  className="glass-card rounded-xl p-4 flex items-center gap-4"
                  initial={{ opacity: 0, x: -20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true }}
                  transition={{ delay: i * 0.1 }}
                >
                  <div className="p-3 rounded-lg" style={{ background: `${THEME.primary}20` }}>
                    <div style={{ color: THEME.primary }}>{feature.icon}</div>
                  </div>
                  <div>
                    <div className="font-orbitron text-white font-semibold">{feature.title}</div>
                    <div className="text-gray-400 text-sm">{feature.desc}</div>
                  </div>
                </motion.div>
              ))}
            </div>
          </motion.div>

          {/* 3D Robot */}
          <motion.div
            className="relative h-[600px] order-1 lg:order-2"
            initial={{ opacity: 0, x: 50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
            transition={{ duration: 0.8 }}
          >
            <Canvas dpr={[1, 2]}>
              <PerspectiveCamera makeDefault position={[0, 0, 6]} />
              <ambientLight intensity={0.3} />
              <pointLight position={[5, 5, 5]} intensity={1} color={THEME.primary} />
              <pointLight position={[-5, -5, -5]} intensity={0.5} color={THEME.secondary} />
              <spotLight position={[0, 10, 0]} angle={0.3} penumbra={1} intensity={0.5} color={THEME.accent} />
              <Suspense fallback={null}>
                <HumanoidRobot />
              </Suspense>
            </Canvas>
          </motion.div>
        </div>
      </div>
    </section>
  );
};

// Technology Section
const TechnologySection = () => {
  const technologies = [
    { icon: <Brain className="w-8 h-8" />, title: 'Artificial Intelligence', desc: 'Advanced neural processing and cognitive systems', color: THEME.primary },
    { icon: <Atom className="w-8 h-8" />, title: 'Machine Learning', desc: 'Self-improving algorithms and pattern recognition', color: THEME.secondary },
    { icon: <Cpu className="w-8 h-8" />, title: 'Quantum Computing', desc: 'Hyper-parallel processing for complex problems', color: THEME.accent },
    { icon: <Bot className="w-8 h-8" />, title: 'Robotics', desc: 'Advanced automation and human-machine collaboration', color: THEME.primary },
    { icon: <Network className="w-8 h-8" />, title: 'Neural Networks', desc: 'Deep learning and brain-inspired computing', color: THEME.secondary },
    { icon: <Lock className="w-8 h-8" />, title: 'Cyber Security', desc: 'Quantum-resistant encryption and protection', color: THEME.accent },
  ];

  return (
    <section id="technology" className="section-padding relative overflow-hidden">
      <div className="absolute inset-0 cyber-grid opacity-30" />

      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
        >
          <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-4">
            <span className="text-white">CORE</span>
            <span className="gradient-text"> TECHNOLOGIES</span>
          </h2>
          <p className="text-gray-400 font-poppins max-w-2xl mx-auto">
            Cutting-edge innovations powering the next era of human evolution
          </p>
        </motion.div>

        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          {technologies.map((tech, i) => (
            <motion.div
              key={i}
              className="glass-card rounded-2xl p-8 hover-lift group"
              initial={{ opacity: 0, y: 50 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.1 }}
              whileHover={{ rotateY: 5, rotateX: 5 }}
              style={{ transformStyle: 'preserve-3d' }}
            >
              <motion.div
                className="inline-flex p-4 rounded-xl mb-6"
                style={{ background: `${tech.color}20` }}
                whileHover={{ scale: 1.1, rotate: 5 }}
              >
                <div style={{ color: tech.color }}>{tech.icon}</div>
              </motion.div>
              <h3 className="font-orbitron text-xl font-bold text-white mb-3 group-hover:gradient-text transition-all">
                {tech.title}
              </h3>
              <p className="text-gray-400 font-poppins leading-relaxed">{tech.desc}</p>
              <motion.div
                className="mt-6 h-1 rounded-full bg-gray-700 overflow-hidden"
                initial={{ width: 0 }}
                whileInView={{ width: '100%' }}
                viewport={{ once: true }}
                transition={{ delay: i * 0.1 + 0.5, duration: 0.5 }}
              >
                <motion.div
                  className="h-full rounded-full"
                  style={{ background: `linear-gradient(90deg, ${tech.color}, transparent)` }}
                />
              </motion.div>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

// Timeline Section
const TimelineSection = () => {
  const timeline = [
    { year: '2025', title: 'AI Foundation', desc: 'Establishment of global neural infrastructure' },
    { year: '2030', title: 'Neural Integration', desc: 'First human-AI neural interfaces deployed' },
    { year: '2040', title: 'Cybernetic Evolution', desc: 'Mass adoption of enhancement technologies' },
    { year: '2050', title: 'Super Intelligence', desc: 'Achievement of artificial superintelligence' },
  ];

  return (
    <section id="timeline" className="section-padding relative overflow-hidden">
      <div className="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
        >
          <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-4">
            <span className="text-white">EVOLUTION</span>
            <span className="gradient-text"> TIMELINE</span>
          </h2>
          <p className="text-gray-400 font-poppins">The path to superintelligence</p>
        </motion.div>

        <div className="relative">
          {/* Timeline Line */}
          <motion.div
            className="absolute left-1/2 top-0 bottom-0 w-1 bg-gradient-to-b from-cyan-400 via-purple-500 to-blue-500"
            style={{
              background: `linear-gradient(180deg, ${THEME.primary}, ${THEME.secondary}, ${THEME.accent})`,
            }}
            initial={{ height: 0 }}
            whileInView={{ height: '100%' }}
            viewport={{ once: true }}
          />

          {timeline.map((item, i) => (
            <motion.div
              key={i}
              className={`relative flex items-center mb-24 ${i % 2 === 0 ? 'flex-row' : 'flex-row-reverse'}`}
              initial={{ opacity: 0, x: i % 2 === 0 ? -50 : 50 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.2 }}
            >
              <div className={`w-5/12 ${i % 2 === 0 ? 'pr-12 text-right' : 'pl-12 text-left'}`}>
                <div className="glass-card rounded-xl p-6 inline-block">
                  <div className="font-orbitron text-2xl font-bold gradient-text">{item.year}</div>
                  <h3 className="font-orbitron text-lg text-white mt-2">{item.title}</h3>
                  <p className="text-gray-400 text-sm mt-1">{item.desc}</p>
                </div>
              </div>

              <motion.div
                className="absolute left-1/2 -translate-x-1/2 w-5 h-5 rounded-full border-4"
                style={{
                  background: THEME.bg,
                  borderColor: THEME.primary,
                }}
                animate={{
                  boxShadow: [`0 0 10px ${THEME.primary}`, `0 0 30px ${THEME.primary}`, `0 0 10px ${THEME.primary}`],
                }}
                transition={{ duration: 2, repeat: Infinity }}
              />

              <div className="w-5/12" />
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

// Data Visualization Section
const DataVisualization = () => {
  const data = [
    { label: 'AI Accuracy', value: 99.9, color: THEME.primary },
    { label: 'Machine Learning', value: 95, color: THEME.secondary },
    { label: 'Automation', value: 88, color: THEME.accent },
    { label: 'Cyber Security', value: 97, color: THEME.primary },
    { label: 'Robotics', value: 92, color: THEME.secondary },
    { label: 'Quantum Computing', value: 78, color: THEME.accent },
  ];

  return (
    <section className="section-padding relative overflow-hidden">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
        >
          <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-4">
            <span className="text-white">PERFORMANCE</span>
            <span className="gradient-text"> METRICS</span>
          </h2>
        </motion.div>

        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-12">
          {data.map((item, i) => (
            <motion.div
              key={i}
              className="glass-card rounded-2xl p-8 text-center"
              initial={{ opacity: 0, scale: 0.8 }}
              whileInView={{ opacity: 1, scale: 1 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.1 }}
            >
              <CircularProgress value={item.value} color={item.color} />
              <div className="font-orbitron text-lg font-bold text-white mt-4">{item.label}</div>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

// Circular Progress Component
const CircularProgress = ({ value, color }: { value: number; color: string }) => {
  const radius = 45;
  const circumference = 2 * Math.PI * radius;
  const offset = circumference - (value / 100) * circumference;

  return (
    <div className="relative w-32 h-32 mx-auto">
      <svg className="w-full h-full transform -rotate-90">
        <circle
          cx="64"
          cy="64"
          r={radius}
          stroke="rgba(255,255,255,0.1)"
          strokeWidth="8"
          fill="transparent"
        />
        <motion.circle
          cx="64"
          cy="64"
          r={radius}
          stroke={color}
          strokeWidth="8"
          fill="transparent"
          strokeDasharray={circumference}
          initial={{ strokeDashoffset: circumference }}
          whileInView={{ strokeDashoffset: offset }}
          viewport={{ once: true }}
          transition={{ duration: 1.5, delay: 0.2 }}
          strokeLinecap="round"
        />
      </svg>
      <motion.div
        className="absolute inset-0 flex items-center justify-center"
        initial={{ opacity: 0 }}
        whileInView={{ opacity: 1 }}
        viewport={{ once: true }}
        transition={{ delay: 0.5 }}
      >
        <span className="font-orbitron text-2xl font-bold text-white">{value}%</span>
      </motion.div>
    </div>
  );
};

// Statistics Section
const StatisticsSection = () => {
  const stats = [
    { value: 100, suffix: 'M+', label: 'Global Users', icon: <Globe /> },
    { value: 500, suffix: '+', label: 'Research Labs', icon: <Brain /> },
    { value: 99.99, suffix: '%', label: 'AI Accuracy', icon: <Zap /> },
    { value: 24, suffix: '/7', label: 'Neural Monitoring', icon: <Eye /> },
  ];

  return (
    <section className="relative py-20 overflow-hidden">
      <div className="absolute inset-0" style={{ background: `linear-gradient(135deg, ${THEME.secondary}20, ${THEME.primary}20)` }} />

      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
          {stats.map((stat, i) => (
            <motion.div
              key={i}
              className="glass-card rounded-2xl p-8 text-center"
              initial={{ opacity: 0, y: 30 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.1 }}
            >
              <motion.div
                className="inline-flex p-4 rounded-xl mb-6"
                style={{ background: `${THEME.primary}20` }}
                animate={{ scale: [1, 1.1, 1] }}
                transition={{ duration: 2, repeat: Infinity, delay: i * 0.2 }}
              >
                <div style={{ color: THEME.primary }}>{stat.icon}</div>
              </motion.div>
              <div className="font-orbitron text-4xl font-bold mb-2">
                <AnimatedCounter value={stat.value} suffix={stat.suffix} />
              </div>
              <div className="text-gray-400 font-poppins">{stat.label}</div>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

// Animated Counter
const AnimatedCounter = ({ value, suffix }: { value: number; suffix: string }) => {
  const [count, setCount] = useState(0);
  const ref = useRef<HTMLSpanElement>(null);

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          let start = 0;
          const duration = 2000;
          const increment = value / (duration / 16);

          const timer = setInterval(() => {
            start += increment;
            if (start >= value) {
              setCount(value);
              clearInterval(timer);
            } else {
              setCount(Math.floor(start * 100) / 100);
            }
          }, 16);
        }
      },
      { threshold: 0.5 }
    );

    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, [value]);

  return <span ref={ref}>{count}{suffix}</span>;
};

// Gallery Section
const GallerySection = () => {
  const images = [
    { url: 'https://images.pexels.com/photos/8386440/pexels-photo-8386440.jpeg?auto=compress&cs=tinysrgb&w=600', title: 'Neural Lab' },
    { url: 'https://images.pexels.com/photos/2599244/pexels-photo-2599244.jpeg?auto=compress&cs=tinysrgb&w=600', title: 'Quantum Core' },
    { url: 'https://images.pexels.com/photos/351265/pexels-photo-351265.jpeg?auto=compress&cs=tinysrgb&w=600', title: 'AI Vision' },
    { url: 'https://images.pexels.com/photos/3913025/pexels-photo-3913025.jpeg?auto=compress&cs=tinysrgb&w=600', title: 'Cyber Hub' },
    { url: 'https://images.pexels.com/photos/1181671/pexels-photo-1181671.jpeg?auto=compress&cs=tinysrgb&w=600', title: 'Human Enhancement' },
    { url: 'https://images.pexels.com/photos/3735766/pexels-photo-3735766.jpeg?auto=compress&cs=tinysrgb&w=600', title: 'Neural Array' },
  ];

  return (
    <section id="gallery" className="section-padding relative overflow-hidden">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
        >
          <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-4">
            <span className="text-white">VISION</span>
            <span className="gradient-text"> GALLERY</span>
          </h2>
          <p className="text-gray-400 font-poppins">Glimpses into our research facilities</p>
        </motion.div>

        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          {images.map((img, i) => (
            <motion.div
              key={i}
              className="relative group overflow-hidden rounded-2xl"
              initial={{ opacity: 0, y: 50 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.1 }}
              whileHover={{ scale: 1.05 }}
            >
              <div className="aspect-video">
                <img
                  src={img.url}
                  alt={img.title}
                  className="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                  loading="lazy"
                />
              </div>
              <div className="absolute inset-0 bg-gradient-to-t from-black/80 via-transparent to-transparent" />
              <motion.div
                className="absolute inset-0 rounded-2xl opacity-0 group-hover:opacity-100"
                style={{ boxShadow: `inset 0 0 30px ${THEME.primary}50` }}
              />
              <div className="absolute bottom-0 left-0 right-0 p-6">
                <h3 className="font-orbitron text-lg font-bold text-white">{img.title}</h3>
              </div>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  );
};

// Testimonials Section
const TestimonialsSection = () => {
  const [current, setCurrent] = useState(0);

  const testimonials = [
    {
      name: 'Dr. Sarah Chen',
      role: 'Neuroscientist, MIT',
      image: 'https://images.pexels.com/photos/3756679/pexels-photo-3756679.jpeg?auto=compress&cs=tinysrgb&w=200',
      quote: 'NeuraCore has revolutionized our understanding of brain-computer interfaces. The potential is unprecedented.',
    },
    {
      name: 'Alex Mercado',
      role: 'AI Research Lead, Stanford',
      image: 'https://images.pexels.com/photos/220453/pexels-photo-220453.jpeg?auto=compress&cs=tinysrgb&w=200',
      quote: 'The quantum computing integration accelerates our neural network training by orders of magnitude.',
    },
    {
      name: 'Dr. Yuki Tanaka',
      role: 'Cybernetics Expert, Tokyo',
      image: 'https://images.pexels.com/photos/733872/pexels-photo-733872.jpeg?auto=compress&cs=tinysrgb&w=200',
      quote: 'The seamless integration of biological and artificial systems represents a defining moment in evolution.',
    },
  ];

  useEffect(() => {
    const timer = setInterval(() => setCurrent((prev) => (prev + 1) % testimonials.length), 5000);
    return () => clearInterval(timer);
  }, [testimonials.length]);

  return (
    <section className="section-padding relative overflow-hidden">
      <div className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
        >
          <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-4">
            <span className="text-white">PIONEER</span>
            <span className="gradient-text"> VOICES</span>
          </h2>
        </motion.div>

        <div className="relative">
          <AnimatePresence mode="wait">
            <motion.div
              key={current}
              className="glass-card rounded-2xl p-8 md:p-12 text-center"
              initial={{ opacity: 0, x: 100 }}
              animate={{ opacity: 1, x: 0 }}
              exit={{ opacity: 0, x: -100 }}
              transition={{ duration: 0.5 }}
            >
              <motion.img
                src={testimonials[current].image}
                alt={testimonials[current].name}
                className="w-24 h-24 rounded-full mx-auto mb-6 border-4 object-cover"
                style={{ borderColor: THEME.primary }}
                animate={{ boxShadow: [`0 0 20px ${THEME.primary}50`, `0 0 40px ${THEME.primary}80`] }}
                transition={{ duration: 2, repeat: Infinity }}
              />
              <p className="text-gray-300 font-poppins text-lg md:text-xl mb-8 italic">
                "{testimonials[current].quote}"
              </p>
              <div className="font-orbitron text-white font-bold">{testimonials[current].name}</div>
              <div className="text-cyan-400 text-sm">{testimonials[current].role}</div>
            </motion.div>
          </AnimatePresence>

          <div className="flex justify-center gap-3 mt-8">
            {testimonials.map((_, i) => (
              <motion.button
                key={i}
                onClick={() => setCurrent(i)}
                className={`w-3 h-3 rounded-full transition-all ${current === i ? 'bg-cyan-400' : 'bg-white/20'}`}
                whileHover={{ scale: 1.3 }}
                animate={{
                  background: current === i ? THEME.primary : 'rgba(255,255,255,0.2)',
                  scale: current === i ? 1.3 : 1,
                }}
              />
            ))}
          </div>
        </div>
      </div>
    </section>
  );
};

// Contact Section
const ContactSection = () => {
  const [formData, setFormData] = useState({ name: '', email: '', subject: '', message: '' });
  const [submitted, setSubmitted] = useState(false);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    setTimeout(() => {
      setSubmitted(true);
      setFormData({ name: '', email: '', subject: '', message: '' });
      setTimeout(() => setSubmitted(false), 3000);
    }, 1500);
  };

  return (
    <section id="contact" className="section-padding relative overflow-hidden">
      <div className="absolute inset-0 cyber-grid opacity-20" />

      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
        >
          <h2 className="font-orbitron text-4xl md:text-5xl font-bold mb-4">
            <span className="text-white">INITIATE</span>
            <span className="gradient-text"> CONTACT</span>
          </h2>
          <p className="text-gray-400 font-poppins">Join the evolution</p>
        </motion.div>

        <div className="grid lg:grid-cols-2 gap-12">
          <motion.div
            initial={{ opacity: 0, x: -50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
          >
            <div className="glass-card rounded-2xl p-8">
              <h3 className="font-orbitron text-2xl font-bold text-white mb-6">Send Neural Signal</h3>

              {submitted ? (
                <motion.div
                  className="text-center py-12"
                  initial={{ scale: 0 }}
                  animate={{ scale: 1 }}
                >
                  <motion.div
                    className="inline-flex p-4 rounded-full mb-4"
                    style={{ background: `${THEME.primary}20` }}
                    animate={{ rotate: [0, 360] }}
                    transition={{ duration: 1 }}
                  >
                    <Shield className="w-8 h-8" style={{ color: THEME.primary }} />
                  </motion.div>
                  <p className="font-orbitron text-cyan-400">Signal Transmitted</p>
                </motion.div>
              ) : (
                <form onSubmit={handleSubmit} className="space-y-6">
                  {['name', 'email', 'subject'].map((field) => (
                    <motion.div
                      key={field}
                      whileFocus={{ scale: 1.02 }}
                    >
                      <label className="block text-gray-400 text-sm mb-2 capitalize">{field}</label>
                      <input
                        type={field === 'email' ? 'email' : 'text'}
                        value={formData[field as keyof typeof formData]}
                        onChange={(e) => setFormData({ ...formData, [field]: e.target.value })}
                        required
                        className="w-full px-4 py-3 cyber-input rounded-lg text-white"
                        placeholder={`Enter your ${field}`}
                      />
                    </motion.div>
                  ))}
                  <div>
                    <label className="block text-gray-400 text-sm mb-2">Message</label>
                    <textarea
                      value={formData.message}
                      onChange={(e) => setFormData({ ...formData, message: e.target.value })}
                      required
                      rows={5}
                      className="w-full px-4 py-3 cyber-input rounded-lg text-white resize-none"
                      placeholder="Transmit your message..."
                    />
                  </div>
                  <motion.button
                    type="submit"
                    className="w-full btn-magnetic px-8 py-4 rounded-lg font-orbitron font-semibold text-white flex items-center justify-center gap-2"
                    style={{ background: `linear-gradient(135deg, ${THEME.primary}, ${THEME.secondary})` }}
                    whileHover={{ scale: 1.02 }}
                    whileTap={{ scale: 0.98 }}
                  >
                    <Send className="w-5 h-5" />
                    Transmit Signal
                  </motion.button>
                </form>
              )}
            </div>
          </motion.div>

          <motion.div
            className="space-y-6"
            initial={{ opacity: 0, x: 50 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true }}
          >
            {[
              { icon: <MapPin />, title: 'Neural Hub', text: 'Silicon Valley, CA' },
              { icon: <Mail />, title: 'Data Link', text: 'connect@neuracore.io' },
              { icon: <Phone />, title: 'Quantum Channel', text: '+1 (888) NEURAL-01' },
            ].map((item, i) => (
              <motion.div
                key={i}
                className="glass-card rounded-xl p-6 flex items-center gap-4"
                whileHover={{ x: 10 }}
              >
                <div className="p-3 rounded-lg" style={{ background: `${THEME.primary}20` }}>
                  <div style={{ color: THEME.primary }}>{item.icon}</div>
                </div>
                <div>
                  <div className="font-orbitron text-white font-semibold">{item.title}</div>
                  <div className="text-gray-400">{item.text}</div>
                </div>
              </motion.div>
            ))}

            <div className="glass-card rounded-xl p-6">
              <h4 className="font-orbitron text-white font-semibold mb-4">Connect</h4>
              <div className="flex gap-4">
                {[Twitter, Github, Linkedin, Instagram].map((Icon, i) => (
                  <motion.a
                    key={i}
                    href="#"
                    className="p-3 glass rounded-lg"
                    whileHover={{ scale: 1.1, y: -5 }}
                    style={{ color: THEME.primary }}
                  >
                    <Icon className="w-5 h-5" />
                  </motion.a>
                ))}
              </div>
            </div>
          </motion.div>
        </div>
      </div>
    </section>
  );
};

// Footer
const Footer = () => {
  const [email, setEmail] = useState('');

  return (
    <footer className="relative overflow-hidden border-t border-white/10 py-16">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
          <div>
            <motion.div
              className="flex items-center gap-3 mb-6"
              animate={{ opacity: [0.8, 1, 0.8] }}
              transition={{ duration: 2, repeat: Infinity }}
            >
              <Brain className="w-10 h-10" style={{ color: THEME.primary }} />
              <span className="font-orbitron text-2xl font-bold gradient-text">NEURACORE</span>
            </motion.div>
            <p className="text-gray-400 font-poppins text-sm leading-relaxed">
              Pioneering the future of human-machine symbiosis through advanced neural interfaces and AI integration.
            </p>
          </div>

          <div>
            <h4 className="font-orbitron text-white font-semibold mb-6">Quick Links</h4>
            <ul className="space-y-3">
              {['About', 'Technology', 'Timeline', 'Contact'].map((link) => (
                <li key={link}>
                  <a href={`#${link.toLowerCase()}`} className="text-gray-400 hover:text-cyan-400 transition-colors font-poppins text-sm">
                    {link}
                  </a>
                </li>
              ))}
            </ul>
          </div>

          <div>
            <h4 className="font-orbitron text-white font-semibold mb-6">Technologies</h4>
            <ul className="space-y-3 text-gray-400 text-sm">
              {['Neural Interfaces', 'Quantum Computing', 'AI Systems', 'Cybernetics'].map((tech) => (
                <li key={tech}>{tech}</li>
              ))}
            </ul>
          </div>

          <div>
            <h4 className="font-orbitron text-white font-semibold mb-6">Newsletter</h4>
            <form className="flex gap-2">
              <input
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="Enter email"
                className="flex-1 px-4 py-2 cyber-input rounded-lg text-white text-sm"
              />
              <motion.button
                className="px-4 py-2 rounded-lg font-orbitron text-sm"
                style={{ background: THEME.primary, color: THEME.bg }}
                whileHover={{ scale: 1.05 }}
              >
                Join
              </motion.button>
            </form>
          </div>
        </div>

        <div className="border-t border-white/10 pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
          <p className="text-gray-400 font-poppins text-sm">
            &copy; 2050 NeuraCore. All rights reserved. Evolving humanity.
          </p>
          <div className="flex gap-6">
            {['Privacy', 'Terms', 'Cookies'].map((item) => (
              <a key={item} href="#" className="text-gray-400 hover:text-cyan-400 transition-colors text-sm">
                {item}
              </a>
            ))}
          </div>
        </div>
      </div>
    </footer>
  );
};

// Back to Top
const BackToTop = () => {
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const handleScroll = () => setVisible(window.scrollY > 500);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  return (
    <motion.button
      onClick={() => window.scrollTo({ top: 0, behavior: 'smooth' })}
      className="fixed bottom-8 right-8 p-4 glass rounded-full z-50"
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: visible ? 1 : 0, y: visible ? 0 : 20 }}
      whileHover={{ scale: 1.1 }}
      style={{ color: THEME.primary }}
    >
      <ArrowUp className="w-6 h-6" />
    </motion.button>
  );
};

// Floating Chatbot
const FloatingChatbot = () => (
  <motion.button
    className="fixed bottom-8 right-24 p-4 rounded-full z-50"
    style={{ background: `linear-gradient(135deg, ${THEME.primary}, ${THEME.secondary})` }}
    animate={{ scale: [1, 1.1, 1] }}
    transition={{ duration: 2, repeat: Infinity }}
    whileHover={{ scale: 1.2 }}
  >
    <MessageCircle className="w-6 h-6 text-white" />
  </motion.button>
);

// ============================================
// MAIN APP
// ============================================
function App() {
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const timer = setTimeout(() => setIsLoading(false), 2500);
    return () => clearTimeout(timer);
  }, []);

  return (
    <div className="min-h-screen" style={{ background: THEME.bg }}>
      <LoadingScreen isLoading={isLoading} />
      <AnimatePresence>
        {!isLoading && (
          <>
            <ScrollProgress />
            <MouseSpotlight />
            <CursorGlow />
            <Navigation />
            <main>
              <HeroSection />
              <TechnologySection />
              <EarthSection />
              <RobotSection />
              <TimelineSection />
              <DataVisualization />
              <StatisticsSection />
              <GallerySection />
              <TestimonialsSection />
              <ContactSection />
            </main>
            <Footer />
            <BackToTop />
            <FloatingChatbot />
          </>
        )}
      </AnimatePresence>
    </div>
  );
}

export default App;
